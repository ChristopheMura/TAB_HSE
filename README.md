# TAB_HSE : communication MQTT et broker Node-RED

Partie réseau du projet **TAB_HSE** (contrôle du port des EPI avec la M5Stack Tab5).
La Tab5 détecte casque, gilet et chaussures par caméra (YOLO) et publie le résultat en MQTT.
Un broker MQTT embarqué dans Node-RED (Aedes) reçoit les trames, les analyse et peut répondre
à une demande d'ouverture critique.

Ce document explique comment reproduire le broker et tester l'ensemble sur un autre ordinateur.

## Architecture

```
┌────────────┐   Wi-Fi    ┌──────────────────────────────────────┐
│  M5 Tab5   │ ─────────► │  PC : Node-RED                       │
│ (client    │   MQTT     │   ├─ broker Aedes   (port 1883)      │
│  MQTT)     │ ◄───────── │   └─ flow : mqtt in → analyse → debug│
└────────────┘            └──────────────────────────────────────┘
```

La Tab5 et le PC doivent être sur le **même réseau** (même box ou même partage de connexion).

## Topics et formats des trames

| Topic | Sens | Émetteur → récepteur | Contenu (JSON) |
|---|---|---|---|
| `Detection` | publié | Tab5 → Node-RED | `{"id":1,"Detection":{"Casque":true,"Gilet":false,"Chaussures":true}}` |
| `demande` | publié | Tab5 → Node-RED | `{"Critique":{"Bouton":true}}` (appui sur le bouton critique) |
| `autorisation` | souscrit | Node-RED → Tab5 | `{"id":1,"autorisation":true}` |

Les booléens doivent être de **vrais** `true` / `false` JSON (pas des chaînes), et les clés sont **sensibles à la casse**.

## Prérequis

- Un PC (Windows, Linux ou macOS) avec **Node.js 20 ou plus** (recommandé).
- **Node-RED 3.0 ou plus**.
- La palette `node-red-contrib-aedes` (broker MQTT dans Node-RED).
- (Optionnel, pour les tests) les clients Mosquitto : `mosquitto_pub` / `mosquitto_sub`.
- Une Tab5 flashée avec le firmware de ce dépôt (voir « Configurer la Tab5 »).

## 1. Installer Node-RED

```bash
npm install -g --unsafe-perm node-red
node-red
```

L'éditeur s'ouvre sur <http://localhost:1880>.

## 2. Installer le broker Aedes

Dans Node-RED : menu ☰ → **Manage palette** → onglet **Install** → chercher
`node-red-contrib-aedes` → **Install**.

## 3. Importer le flow

1. Menu ☰ → **Import** → sélectionner `node-red/flows.json` (fichier du dépôt).
2. Cliquer sur **Deploy**.

Le flow contient :

| Nœud | Réglage |
|---|---|
| `aedes broker` | port **1883**, persistance mémoire |
| `mqtt in` | topic `Detection`, QoS 1, serveur `127.0.0.1:1883` |
| `function` (2 sorties) | lit `msg.payload.Detection`, sort « conforme » (sortie 1) ou « alerte » avec la liste des EPI manquants (sortie 2) |
| `debug` | affichage dans la barre latérale de debug |

Le nœud `mqtt in` est un **client** du broker Aedes qui tourne dans le même Node-RED :
c'est pour cela que son serveur est `127.0.0.1`. L'adresse à donner à la Tab5 est, elle,
l'IP du PC sur le réseau (voir étape 5).

### Pour tester l'autorisation critique (optionnel)

Ajouter un nœud `inject` (payload JSON `{"id":1,"autorisation":true}`) relié à un nœud
`mqtt out` (topic `autorisation`, même serveur MQTT). Un clic sur l'inject doit afficher
« OUVERTURE CRITIQUE AUTORISEE » sur la Tab5.

## 4. Authentification (utilisateur / mot de passe)

1. Double-clic sur le nœud `aedes broker` → onglet **Security** → renseigner **Username** et **Password**
   (vides = authentification désactivée).
2. Dans la config du serveur du nœud `mqtt in` (crayon) → onglet **Security** → mêmes identifiants.
3. **Deploy**.

> Les identifiants ne sont pas exportés dans `flows.json` (Node-RED les stocke à part,
> dans `flows_cred.json`). Chaque utilisateur doit les saisir sur sa machine.

## 5. Trouver l'IP du PC et ouvrir le port

IP du PC sur le réseau commun avec la Tab5 :

- Windows : `ipconfig`
- Linux / macOS : `ip a` ou `ifconfig`

Ne pas utiliser `127.0.0.1` ni `localhost` dans le code de la Tab5 : ce serait la Tab5 elle-même.

Ouvrir le port 1883 en entrée :

```powershell
# Windows (PowerShell administrateur)
New-NetFirewallRule -DisplayName "MQTT 1883" -Direction Inbound -Protocol TCP -LocalPort 1883 -Action Allow
```

```bash
# Linux (ufw)
sudo ufw allow 1883/tcp
```

Sous Windows, un réseau de type « Public » bloque souvent les connexions entrantes : vérifier la règle ci-dessus.

## 6. Configurer la Tab5

Copier `net_config.example.h` en `net_config.h` et l'adapter (ce fichier ne doit **pas** être versionné) :

```c
#define NET_WIFI_SSID      "MON_RESEAU"
#define NET_WIFI_PASSWORD  "MON_MOT_DE_PASSE_WIFI"

#define NET_MQTT_URI       "mqtt://192.168.1.10:1883"   // IP du PC (étape 5)
#define NET_MQTT_CLIENT_ID "tab5-hse"
#define NET_MQTT_USER      "tab5"
#define NET_MQTT_PASS      "MOT_DE_PASSE_MQTT"
#define NET_DEVICE_ID      1

#define NET_TOPIC_DEMANDE       "demande"
#define NET_TOPIC_AUTORISATION  "autorisation"
#define NET_TOPIC_DETECTION     "Detection"

// 1 = publier aussi les refus (recommandé pour les tests)
// 0 = publier uniquement quand l'accès est validé
#define NET_PUBLISH_ON_DENIED 1
```

Points à connaître sur le comportement de la Tab5 :

- Avec `NET_PUBLISH_ON_DENIED 0`, rien n'est publié tant que casque, gilet et chaussures ne sont pas tous détectés : Node-RED ne reçoit alors **jamais** d'alerte.
- Le verdict n'est publié qu'**une fois par passage** : pour renvoyer une trame, sortir du champ de la caméra puis revenir.
- Si le verdict reste en vérification plus de 10 s, les EPI obligatoires encore inconnus sont considérés absents (refus publié).

Sur l'écran de la Tab5, la ligne du bas doit afficher `Wi-Fi : connecte   MQTT : connecte`.

## 7. Tester sans la Tab5

Depuis un terminal (avec les clients Mosquitto installés), en remplaçant l'IP, l'utilisateur et le mot de passe :

```bash
# Un EPI manquant : la sortie « alerte » doit lister "Gilet"
mosquitto_pub -h 192.168.1.10 -u tab5 -P MOT_DE_PASSE_MQTT -t Detection \
  -m '{"id":1,"Detection":{"Casque":true,"Gilet":false,"Chaussures":true}}'

# Tout est conforme
mosquitto_pub -h 192.168.1.10 -u tab5 -P MOT_DE_PASSE_MQTT -t Detection \
  -m '{"id":1,"Detection":{"Casque":true,"Gilet":true,"Chaussures":true}}'
```

Résultat attendu dans la barre latérale **debug** de Node-RED :
`{conforme: false, manquants: ["Gilet"]}` pour le premier, `{conforme: true, manquants: []}` pour le second.

Test de l'authentification : la même commande **sans** `-u` / `-P` doit être refusée.

## 8. Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `MQTT : deconnecte` sur la Tab5 | IP du broker fausse, PC sur un autre réseau, pare-feu | Vérifier l'IP (étape 5), le réseau, la règle de pare-feu |
| `Connexion refusee par le broker, code 4 ou 5` | Mauvais identifiants | Vérifier user/mot de passe côté Tab5 **et** côté `mqtt in` |
| Connecté mais aucun message reçu | `NET_PUBLISH_ON_DENIED 0`, ou verdict resté en vérification | Passer à 1, vérifier le log série (ligne `-> Detection`) |
| `Failed to parse JSON string` dans Node-RED | Message non JSON sur le topic (souvent le *birth message* du nœud broker) | Config du serveur MQTT → onglet **Messages** → vider le topic de Birth message |
| `Trame invalide` dans le debug | Clé `Detection` absente ou mal écrite | Vérifier la casse et la structure de la trame |
| Un seul message par passage devant la caméra | Comportement voulu (une publication par verdict) | Sortir du champ puis revenir |
| Le port 1883 est déjà utilisé | Un Mosquitto ou autre broker tourne sur le PC | L'arrêter, ou changer le port d'Aedes et de la Tab5 |

## 9. Sécurité : limites connues

- L'authentification protège contre un client qui ne connaît pas le mot de passe, **pas contre l'écoute du réseau** :
  sans TLS, le mot de passe circule en clair dans le paquet de connexion MQTT.
- Le nœud Aedes n'a **qu'un seul compte** et aucune ACL : la Tab5 et Node-RED partagent les mêmes droits.
  Pour des droits distincts par client et par topic (par exemple seul Node-RED peut publier sur `autorisation`),
  utiliser **Mosquitto** avec un `password_file` et un `acl_file`, et pointer Node-RED et la Tab5 vers lui.
- Les secrets (Wi-Fi, MQTT) sont écrits dans le firmware. Ne jamais les versionner.

## Structure du dépôt suggérée

```
.
├── README.md
├── node-red/
│   └── flows.json            # flow exporté (sans identifiants)
├── firmware/
│   └── main/
│       ├── net.c / net.h
│       ├── net_config.example.h
│       └── ...
└── .gitignore                # doit contenir : net_config.h, flows_cred.json
```
