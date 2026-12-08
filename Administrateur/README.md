# TAB_HSE — Tablette Administrateur (M5Stack Tab5)

Interface de supervision qui tourne sur une **M5Stack Tab5** (ESP32-P4). Elle affiche en temps réel l'état des tablettes « postes » (détection des EPI : casque, gilet, chaussures) et l'état de la porte. Quand un poste envoie une **demande critique**, l'administrateur peut **autoriser ou refuser le passage**.

- **EPI complets** : la porte s'ouvre directement, sans l'administrateur.
- **EPI manquants et bouton critique appuyé** : c'est l'administrateur qui décide.

---

## Architecture

```
  Tab5 Poste 1 ─┐
  Tab5 Poste N ─┼──► Broker MQTT : Node-RED (nœud aedes) ◄──► Tab5 ADMIN (ce code)
  Porte        ─┘      172.20.10.2:1883 + authentification
```

Tous les appareils doivent être sur **le même réseau Wi-Fi 2,4 GHz**.

## Topics et messages MQTT

| Topic | Admin | Exemple de message |
|---|---|---|
| `Detection` | **lit** | `{"id":1,"Detection":{"Casque":true,"Gilet":false,"Chaussures":true}}` |
| `demande` | **lit** | `{"id":1,"Bouton":true}` |
| `DoorState` | **lit** | `{"id":1,"State":true}` (`true` = porte ouverte, `false` = fermée) |
| `autorisation` | **publie** | `{"id":1,"Autorisation":true}` |

- Un **passage** est compté à chaque transition porte **ouverte → fermée**.
- La lecture des messages est **tolérante** :
  - `id`, `Id` et `ID` sont acceptés, ainsi qu'une valeur `1`, `1.0` ou `"1"` ;
  - `true`/`false`, `1`/`0` et `"open"`/`"closed"` sont acceptés.

## Interface

- **Un widget par poste**, jusqu'à 6, affichés dès le démarrage. Chaque widget montre :
  - les EPI (pastilles vertes, rouges, ou grises « ? ») ;
  - l'état de la porte ;
  - le nombre de passages et de détections ;
  - le dernier ordre de l'administrateur.
- **La bordure** change de couleur :
  - **verte** si les EPI sont complets ;
  - **rouge** s'il en manque ;
  - **orange clignotante** en cas de demande critique, avec les boutons **AUTORISER** et **REFUSER** ;
  - **grise** si le poste est hors ligne.
- **Le bandeau** du haut affiche les postes en ligne, les alertes, le total des passages, l'état du Wi-Fi et du MQTT, et le dernier événement.
- **Le mode démo** (`DEMO_MODE = true`) génère de fausses données, sans réseau.

## Installation (Arduino IDE 2.x)

1. Ajoute l'URL du gestionnaire de cartes : `https://static-cdn.m5stack.com/resource/arduino/package_m5stack_index.json`
2. Dans le gestionnaire de cartes, installe **M5Stack** (version 3.2.2 ou plus récente).
3. Installe les bibliothèques **M5Unified**, **M5GFX**, **PubSubClient** et **ArduinoJson** (v7).
4. Choisis la carte **M5Tab5** et le bon port COM.
5. Passe la tablette en mode téléchargement : appui long sur reset jusqu'à ce que la LED verte clignote vite.
6. Clique sur **Téléverser**.

## Configuration

En haut de `Tab5_Admin_EPI.ino` :

```cpp
const char* WIFI_SSID  = "MON_WIFI";
const char* WIFI_PASS  = "MON_MOT_DE_PASSE";
const char* MQTT_HOST  = "172.20.10.2";
const char* MQTT_USER  = "UTILISATEUR_MQTT";   // identifiants du nœud aedes
const char* MQTT_PASSW = "MOT_DE_PASSE_MQTT";
const bool  DEMO_MODE    = false;
const bool  DEBUG_SERIAL = false;   // true = messages dans le moniteur série
```

> ⚠️ Remplace les valeurs **localement** et ne pousse jamais les vrais mots de passe sur ce dépôt public.

## Sécurité

- Le broker (nœud aedes de Node-RED) exige un **nom d'utilisateur et un mot de passe** (onglet Security du nœud).
- Une connexion sans ces identifiants est refusée.
- **Limites** :
  - le compte est commun à tous les appareils ;
  - il n'y a pas de contrôle des droits par topic (ACL) ;
  - il n'y a pas de chiffrement TLS.

## Tester

```
mosquitto_pub -h 172.20.10.2 -u <user> -P <mdp> -t Detection -m "{\"id\":1,\"Detection\":{\"Casque\":true,\"Gilet\":false,\"Chaussures\":true}}"
mosquitto_pub -h 172.20.10.2 -u <user> -P <mdp> -t demande   -m "{\"id\":1,\"Bouton\":true}"
mosquitto_pub -h 172.20.10.2 -u <user> -P <mdp> -t DoorState -m "{\"id\":1,\"State\":true}"
mosquitto_pub -h 172.20.10.2 -u <user> -P <mdp> -t DoorState -m "{\"id\":1,\"State\":false}"
```

Après les deux messages `DoorState`, le poste 1 affiche « Passages : 1 ».

Pour voir les décisions de l'admin : `mosquitto_sub -h 172.20.10.2 -u <user> -P <mdp> -t autorisation -v`
