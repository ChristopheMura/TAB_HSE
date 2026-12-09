# TAB_HSE : reconstruire et compiler le projet sur un autre ordinateur

Projet : contrôle du port des EPI sur M5Stack Tab5 (ESP32-P4 v1.0 + ESP32-C6), caméra SC202CS, modèle YOLO26n quantifié (esp-dl), interface LVGL, Wi-Fi + MQTT.
Environnement : Windows, VS Code + PlatformIO, plateforme pioarduino, framework ESP-IDF 5.5.5.

État au 19/11/2026 :

| Fonction | État |
|---|---|
| Boot, écran LVGL, caméra (couleurs corrigées) | validé |
| Modèle 320 chargé depuis la flash, 11 classes | validé |
| Inférence sur le flux (image redressée par le PPA), ~0,7 s | validé |
| Décision EPI + interface à indicateurs (~3 s pour un verdict) | validé |
| Wi-Fi (C6 via esp_hosted) + MQTT, bouton critique | validé |

---

## 1. Ce qu'il faut emporter

Le plus simple est que le dépôt git du projet contienne tout ce qui suit. Vérifie-le avant de changer de machine (`git status` doit être propre, puis copie le dossier ou pousse le dépôt sur GitHub/GitLab).

| Élément | Pourquoi |
|---|---|
| `platformio.ini`, `sdkconfig.defaults`, `partitions.csv`, `CMakeLists.txt` (racine) | configuration du build |
| `dependencies.lock` | fige les versions exactes des composants qui fonctionnent |
| `src/` (tous les fichiers, dont `idf_component.yml` et `CMakeLists.txt`) | code de l'application |
| `components/esp_ipa`, `components/esp_video`, `components/esp_hosted` | **composants Espressif patchés à la main** (section 6). Sans eux : image verte/jaune et build impossible |
| `yolo26n_ppe_320_s8_p4.espdl` (et le 640 si besoin) | modèle à écrire dans la flash (section 7). Le mettre dans le dépôt, par exemple `models/` |
| `.gitignore` | voir ci-dessous |

Ne pas emporter (régénérés automatiquement) : `.pio/`, `managed_components/`, `sdkconfig.tab5`.

`.gitignore` :

```
.pio/
.vscode/
managed_components/
sdkconfig.tab5
*.bak
```

---

## 2. Installer les outils (une fois par machine)

1. **Git pour Windows**, **VS Code**, puis l'extension **PlatformIO IDE** dans VS Code.
2. **Exclusions Windows Defender** (Sécurité Windows > Protection contre les virus et menaces > Gérer les paramètres > Exclusions) :
   - `C:\Users\<user>\.platformio`
   - le dossier du projet
   - `C:\dev\esp-dl`

   Sans elles : builds très lents et erreurs `PermissionError: [WinError 32]`.
3. **Désactiver la reconstruction automatique de l'index PlatformIO** (sinon VS Code relance une configuration CMake en parallèle du build, cause de `WinError 32`) : `Ctrl+Shift+P` > « Preferences: Open User Settings (JSON) », ajouter :

   ```json
   "platformio-ide.autoRebuildAutocompleteIndex": false
   ```
4. **Placer le projet dans un chemin court et hors OneDrive**, par exemple `C:\dev\TAB_HSE`. Le chemin ne doit pas contenir d'espace (une des corrections d'`esp_hosted` en dépend).
5. Optionnel, pour accélérer la configuration :

   ```powershell
   setx IDF_COMPONENT_CHECK_NEW_VERSION 0
   ```

---

## 3. Récupérer esp-dl (même version que le projet)

```powershell
git clone --depth 1 --branch v3.3.14 https://github.com/espressif/esp-dl.git C:\dev\esp-dl
```

Le chemin `C:/dev/esp-dl` est écrit en dur dans `src/idf_component.yml` : le respecter, ou modifier ce fichier.

---

## 4. Fichiers de configuration (contenu de référence)

### 4.1 `platformio.ini`

```ini
[env:tab5]
; Version FIGEE de la plateforme : "stable" peut changer et casser le support du P4 v1.x
platform = https://github.com/pioarduino/platform-espressif32/releases/download/55.03.312-1/platform-espressif32.zip
framework = espidf
board = m5stack-tab5-p4
board_build.partitions = partitions.csv
monitor_speed = 115200
```

La carte `m5stack-tab5-p4` est indispensable : elle cible le silicium P4 « pré-v3 » de la Tab5.

### 4.2 `sdkconfig.defaults`

```
# Console sur l'USB-C et revision de puce (Tab5 = ESP32-P4 v1.x)
CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y
CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y

# Flash et partitions
CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y
CONFIG_PARTITION_TABLE_CUSTOM=y
CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="partitions.csv"

# Pile de la tache principale (esp-dl)
CONFIG_ESP_MAIN_TASK_STACK_SIZE=16384

CONFIG_CODEC_I2C_BACKWARD_COMPATIBLE=n

# PSRAM
CONFIG_SPIRAM=y
CONFIG_SPIRAM_SPEED_200M=y
CONFIG_IDF_EXPERIMENTAL_FEATURES=y

# Camera
CONFIG_FREERTOS_HZ=1000
CONFIG_ESP_VIDEO_ENABLE_ISP_PIPELINE_CONTROLLER=y
CONFIG_CAMERA_SC202CS=y
CONFIG_CAM_CTRL_SPI_ENABLE=n

# LVGL 9
CONFIG_LV_CONF_SKIP=y
CONFIG_LV_BUILD_EXAMPLES=n
CONFIG_LV_USE_CLIB_MALLOC=y
CONFIG_LV_USE_CLIB_SPRINTF=y
CONFIG_LV_USE_CLIB_STRING=y
CONFIG_LV_USE_OBSERVER=y
CONFIG_LV_USE_SYSMON=y
CONFIG_LV_USE_PERF_MONITOR=y
CONFIG_LV_FONT_MONTSERRAT_28=y
CONFIG_LV_FONT_MONTSERRAT_40=y

# Wi-Fi via l'ESP32-C6 (esp_hosted, SDIO)
CONFIG_ESP_HOSTED_CP_TARGET_ESP32C6=y
CONFIG_ESP32P4_TAB5_C6_BOARD=y
CONFIG_ESP_HOSTED_HOST_TRANSPORT_BUS_SDIO=y
CONFIG_SPIRAM_TRY_ALLOCATE_WIFI_LWIP=y
```

### 4.3 `partitions.csv`

```
# Name,    Type, SubType, Offset,   Size
nvs,       data, nvs,     0x9000,   0x6000
phy_init,  data, phy,     0xf000,   0x1000
factory,   app,  factory, 0x10000,  8M
model320,  data, spiffs,  0x810000, 4M
```

Le firmware fait ~3,3 Mo : la partition par défaut (1,5 Mo) est trop petite.

### 4.4 `src/idf_component.yml`

```yaml
dependencies:
  espressif/m5stack_tab5: "^1.3.0"
  espressif/yolo26:
    version: "*"
    override_path: "C:/dev/esp-dl/models/yolo26"
  espressif/esp_wifi_remote: "*"
  espressif/esp_hosted: ">=3.0.9"
```

Versions résolues et validées (figées par `dependencies.lock`) : m5stack_tab5 1.3.3, lvgl 9.6.0, esp_lvgl_port 2.9.0, esp_video 2.6.0, esp_ipa 2.5.0, esp_cam_sensor 2.7.0, esp-dl 3.3.14, esp_wifi_remote 1.6.5, esp_hosted 3.1.0.

### 4.5 `CMakeLists.txt` (racine) et `src/CMakeLists.txt`

Ce sont les fichiers créés par l'assistant PlatformIO pour un projet ESP-IDF ; les reprendre du dépôt. À défaut, contenu standard :

`CMakeLists.txt` (racine) :

```cmake
cmake_minimum_required(VERSION 3.16.0)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(TAB_HSE)
```

`src/CMakeLists.txt` :

```cmake
FILE(GLOB_RECURSE app_sources ${CMAKE_SOURCE_DIR}/src/*.*)
idf_component_register(SRCS ${app_sources})
```

---

## 5. Code de l'application (`src/`)

| Fichier | Rôle |
|---|---|
| `main.c` | Démarre l'écran (LVGL épinglé sur le cœur 0), l'interface, le réseau, le modèle, puis la caméra. Le rappel vidéo ne fait que `ia_submit_frame()` (pas d'affichage du flux) |
| `app_video.c/.h` | Gestion V4L2 de la caméra (repris de l'exemple Espressif `display_camera_video`) |
| `ia.cpp/.h` | Chargement du modèle depuis la partition `model320` ; à chaque image libre, le PPA tourne l'image de 270° et la réduit à la taille du modèle (180x320 pour le 320) ; tâche d'inférence sur le cœur 1 ; décision ; mise à jour de l'interface ; publication MQTT `detection` sur changement de verdict |
| `ppe_classes.hpp` | Noms des 11 classes du modèle (ordre du `data.yaml`) |
| `ppe_decision.h` | Logique de décision : seuils (présent 0,50 / absent 0,40), lissage sur 4 inférences, une seule personne, EPI obligatoires (`required`) |
| `ui.c/.h` | Bandeau de verdict, ligne « Personne », une ligne par EPI, bouton rouge « Demande d'ouverture critique », état Wi-Fi/MQTT |
| `net.c/.h` | Alimentation du C6, Wi-Fi station, client MQTT, abonnement `Autorisation`, publications `demande` et `detection` |
| `net_config.h` | **SSID et mot de passe Wi-Fi (2,4 GHz)**, URI du broker `mqtt://192.168.1.10:1883`, noms des topics |

Classes du modèle (indices 0 à 10) : `helmet`, `gloves`, `vest`, `boots`, `goggles`, `none`, `Person`, `no_helmet`, `no_goggle`, `no_gloves`, `no_boots`. Pas de `no_vest` : l'absence de gilet est déduite de « personne vue, gilet non vu » sur 4 inférences.

Messages MQTT :

| Topic | Sens | Contenu |
|---|---|---|
| `demande` | publié (bouton rouge) | `{"Critique":{"Bouton":true}}` |
| `Autorisation` | souscrit | `{"Critique":{"Autorisation":true}}` (la variante `Aurotisation` est aussi acceptée) |
| `detection` | publié (accès validé) | `{"Detection":{"Casque":true,"Gilet":true,"Chaussures":false}}` |

---

## 6. Les trois composants patchés (`components/`)

**Si `components/` est dans le dépôt, il n'y a rien à refaire.** Cette section sert à les recréer s'ils ont été perdus.

Méthode générale : lancer un premier build (il échouera ou donnera une image fausse, peu importe) pour que le gestionnaire télécharge les composants dans `managed_components`, fermer VS Code, puis :

```powershell
New-Item -ItemType Directory components -Force
Move-Item managed_components\espressif__esp_ipa    components\esp_ipa
Move-Item managed_components\espressif__esp_video  components\esp_video
Move-Item managed_components\espressif__esp_hosted components\esp_hosted
```

puis appliquer les correctifs ci-dessous, supprimer `.pio` et recompiler.

### 6.1 `esp_ipa` : image verdâtre

Symptôme : `W esp_video_init: failed to get configuration to initialize ISP controller`, image verte.
Cause : la bibliothèque précompilée contient un objet de test qui masque la configuration du capteur SC202CS.

```powershell
$lib = "components\esp_ipa\lib\esp32p4\v5.5\libesp_ipa_p4_less_v3.a"
Copy-Item $lib "$lib.bak"
& "$env:USERPROFILE\.platformio\packages\toolchain-riscv32-esp\bin\riscv32-esp-elf-ar.exe" d $lib esp_video_ipa_config.c.obj
```

### 6.2 `esp_video` : image jaunâtre

Symptôme : `E ISP_CCM: Matrix[2][2] value ... is out of range [-4, 4]` en boucle, image jaune sous lumière chaude.
Cause : sur P4 v1.x la balance des blancs passe par la matrice de couleur, limitée à ±4.

Dans `components\esp_video\src\device\esp_video_isp_device.c`, fonction `isp_init_ccm_param`, ajouter juste avant l'accolade fermante finale :

```c
    /* Tab5 / P4 v1.x : borner les coefficients pour eviter le rejet de la matrice */
    for (int i = 0; i < ISP_CCM_DIMENSION; i++) {
        for (int j = 0; j < ISP_CCM_DIMENSION; j++) {
            if (ccm_config->matrix[i][j] > 3.99f) {
                ccm_config->matrix[i][j] = 3.99f;
            } else if (ccm_config->matrix[i][j] < -3.99f) {
                ccm_config->matrix[i][j] = -3.99f;
            }
        }
    }
```

### 6.3 `esp_hosted` : options `-include` incompatibles avec pioarduino

pioarduino découpe et trie les options de compilation et les applique à tous les composants, y compris le bootloader. Trois modifications :

1. `components\esp_hosted\host\eh_host_config\CMakeLists.txt`, ligne ~21, remplacer
   `"SHELL:-include eh_host_port_master_config.h"`
   par
   `"-include${CMAKE_CURRENT_LIST_DIR}/include/eh_host_force_include.h"`

2. Créer `components\esp_hosted\host\eh_host_config\include\eh_host_force_include.h` :

   ```c
   /* Inclusion forcee par pioarduino dans TOUS les fichiers (y compris le bootloader).
    * On ne charge la configuration esp_hosted que lorsqu'elle existe. */
   #pragma once
   #include "sdkconfig.h"
   #if !defined(BOOTLOADER_BUILD) && defined(CONFIG_ESP_HOSTED_CP_TARGET_ESP32C6)
   #include "eh_host_port_master_config.h"
   #endif
   ```

3. `components\esp_hosted\port\idf_components\esp_wifi_remote\CMakeLists.txt`, ligne ~49, remplacer
   `"SHELL:-include assert.h"` par `"-includeassert.h"`

Les numéros de ligne valent pour esp_hosted 3.1.0 ; sur une autre version, chercher avec :

```powershell
Get-ChildItem components\esp_hosted -Recurse -Include CMakeLists.txt,*.cmake | Select-String -SimpleMatch "-include" | Where-Object { $_.Line -notmatch '^\s*#' }
```

---

## 7. Écrire le modèle dans la flash (une fois par carte)

Le modèle n'est pas dans le firmware : il vit dans la partition `model320` (0x810000). Une Tab5 déjà programmée l'a encore ; une carte neuve ou entièrement effacée doit le recevoir.

```powershell
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" pkg exec -p tool-esptoolpy -- esptool.py --chip esp32p4 --port COM6 --baud 1500000 write-flash 0x810000 "C:\dev\TAB_HSE\models\yolo26n_ppe_320_s8_p4.espdl"
```

Adapter le port COM. Pour passer au modèle 640, écrire `yolo26n_ppe_640_s8_p4.espdl` à la même adresse : le code s'adapte seul à la taille d'entrée (inférence ~2,5 s ou plus).

---

## 8. Premier build et vérification

VS Code fermé, dans un PowerShell à la racine du projet :

```powershell
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" run -t upload -t monitor
```

- Le premier build télécharge la plateforme, la toolchain et ~28 composants : 10 à 20 minutes. Ne pas l'interrompre.
- **Juste après l'installation de la plateforme**, vérifier le Core (section 9, ligne 2) :

  ```powershell
  & "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" --version
  ```

  Il doit afficher `6.2.0` sans `.post1`.

Log de démarrage attendu (dans l'ordre) :

```
I app_init: Compile time:     <date et heure du build>
I efuse_init: Chip rev:         v1.0
I M5Stack Tab5: Display initialized with resolution 720x1280
I ia: Entree 'images' : [1, 320, 320, 3]
I ia: Classes dans le modele : 11, dans ppe_classes.hpp : 11
I ia: Tache d'inference demarree
I net: Wi-Fi connecte, IP 192.168.1.x
I net: MQTT connecte a mqtt://192.168.1.10:1883
I sc202cs: Detected Camera sensor PID=0xeb52
I ia: Image modele : 180x320 (camera 1280x720, rotation 270, echelle 0.2500)
I ia: pre 20 | inf ~700 | post 2 ms | ...
```

Absents du log (sinon un correctif de la section 6 manque) : `failed to get configuration to initialize ISP controller`, `ISP_CCM ... out of range`.

Toujours vérifier la ligne `Compile time` : c'est le seul moyen de savoir quel firmware tourne. Le bouton Build de VS Code ne flashe pas.

Côté PC : un broker MQTT doit écouter sur le port 1883 de 192.168.1.10 (nœud broker aedes dans Node-RED, ou Mosquitto), pare-feu Windows ouvert sur ce port.

---

## 9. Dépannage : erreurs rencontrées et solutions

| Symptôme | Cause | Solution |
|---|---|---|
| `Failed to install Python dependencies into penv`, puis `No module named 'urllib3'` | installation de l'environnement Python interrompue | fermer VS Code, supprimer `C:\Users\<user>\.platformio\penv`, rouvrir VS Code |
| `IncompatiblePlatform ... not compatible with PlatformIO Core v6.2.0-post.1` | bug pioarduino (issue #563) | `& "$env:USERPROFILE\.platformio\penv\Scripts\pip.exe" install -U "pioarduino==6.2.0"`. Si la `.post1` revient : fichier `constraints.txt` contenant `pioarduino==6.2.0` et `setx UV_CONSTRAINT <chemin>` |
| Boucle `Guru Meditation Error: Illegal instruction` à `entry 0x4ffac2c0` | firmware compilé pour P4 v3.x | `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` + carte `m5stack-tab5-p4` |
| `undefined reference to _bss_start_low` / `dram_high_seg not declared` | scripts de liens incohérents v1.x/v3.x | carte `m5stack-tab5-p4`, supprimer `.pio` et `sdkconfig.tab5` |
| `PermissionError: [WinError 32]` dans `managed_components\...` | fichier verrouillé par VS Code (index PlatformIO) ou Defender | fermer VS Code, supprimer `managed_components`, compiler depuis PowerShell ; exclusions Defender ; `autoRebuildAutocompleteIndex: false` |
| `linker.lf fragment is not found` | cache CMake périmé après déplacement de composants | supprimer `.pio` |
| `cannot specify '-o' with '-c' ... with multiple files` | option `-include` d'esp_hosted coupée par pioarduino | section 6.3 |
| `eh_host_port_master_config.h: No such file or directory` | idem, appliquée à tous les composants | section 6.3 (chemin complet) |
| `#error "No Slave Target or more than one Slave Target was defined."` dans `bootloader\...` | idem, appliquée au bootloader | section 6.3 (en-tête `eh_host_force_include.h`) |
| Image verte | objet parasite dans esp_ipa | section 6.1 |
| Image jaune, `ISP_CCM out of range` | limite ±4 de la matrice sur P4 v1.x | section 6.2 |
| Mauvaises détections, personnes « couchées » | image caméra non redressée (capteur tourné de 270°) | déjà corrigé dans `ia.cpp` (rotation PPA) |
| Inférence ~1,5 s au lieu de 0,7 s | affichage du flux vidéo plein écran (bande passante PSRAM) | ne pas afficher le flux, ou une image sur 2-3 |
| Le firmware ne semble pas changer | build non flashé, ou mauvais projet sélectionné dans VS Code | `pio run -t upload -t monitor` en une commande ; vérifier `Compile time` |
| `pio` non reconnu dans PowerShell | pas dans le PATH | terminal PlatformIO de VS Code, ou `& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe"` |

Règles :
- Supprimer `sdkconfig.tab5` et `.pio` seulement si `sdkconfig.defaults`, `platformio.ini`, un `idf_component.yml`, `partitions.csv` ou un `CMakeLists.txt` change. Pour une modification de `.c`/`.cpp`/`.h`, le build est incrémental (15 à 20 s).
- « Reading CMake configuration... » s'affiche à chaque build : ce n'est pas forcément une reconfiguration.
- Faire un commit git après chaque étape qui fonctionne.


## Sources

- BSP Tab5 et exemple caméra : https://components.espressif.com/components/espressif/m5stack_tab5
- esp_video, esp_ipa, esp_cam_sensor : https://github.com/espressif/esp-video-components
- esp-dl et composant yolo26 : https://github.com/espressif/esp-dl
- esp_hosted (réglage Tab5) : https://github.com/espressif/esp-hosted-mcu
- Bug Core 6.2.0.post1 : https://github.com/pioarduino/platform-espressif32/issues/563
- Doc M5Stack Tab5 (brochage) : https://docs.m5stack.com/en/core/Tab5

---

## Tester le système sur un autre réseau LAN

Les paramètres réseau sont dans le fichier **`net_config.h`** (même dossier que `net.c`). Pour tester sur un autre réseau, modifie ces lignes :

| Macro | À mettre |
|---|---|
| `NET_WIFI_SSID` | le nom (SSID) du nouveau réseau Wi-Fi |
| `NET_WIFI_PASSWORD` | le mot de passe de ce réseau |
| `NET_MQTT_URI` | `mqtt://<IP du PC qui héberge le broker>:1883`. L'adresse IP change d'un réseau à l'autre |

`NET_MQTT_USER` et `NET_MQTT_PASS` restent inchangés, tant que le broker (Node-RED / aedes) utilise les mêmes identifiants.

Procédure :

1. Modifier `net_config.h`.
2. Recompiler et reflasher la Tab5 (PlatformIO : *Upload*).
3. Ouvrir le moniteur série et vérifier la ligne `MQTT connecte a ...`.

Points à vérifier :

- Le réseau doit être en **2,4 GHz** : l'ESP32-C6 de la Tab5 ne gère pas le 5 GHz.
- Le PC du broker et la Tab5 sont sur le même réseau local.
- Le port **1883** n'est pas bloqué par le pare-feu du PC.
- Les autres tablettes (administrateur, porte) doivent utiliser le même réseau et le même broker. Si leur configuration est séparée, la modifier aussi.
