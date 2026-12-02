# Project Permafrost: Frostbite — Documentation

Ce document décrit trois choses :

1. [Le GameDev Agent et les MCP](#partie-1--le-gamedev-agent-et-les-mcp) utilisés pour créer le jeu.
2. [Le pipeline de génération des sprites et de la musique](#partie-2--pipeline-de-génération-des-sprites-et-de-la-musique).
3. [La description du jeu et de ses fonctionnalités](#partie-3--description-du-jeu-et-fonctionnalités).

Documents complémentaires à la racine du dépôt : `README.md` (mise en route), `Permafrost.txt` (GDD complet), `ART_DIRECTION.md` (direction artistique et prompts), `SOUNDS.md` (crédits et licences audio), et les plans de développement (`permafrost-plan.md`, `conclave-plan.md`, `settings-menu-plan.md`, `snow-*-plan.md`, `gameover-fx-plan.md`).

---

## Partie 1 — Le GameDev Agent et les MCP

### 1.1 Le GameDev Agent

Le jeu a été développé avec **Bob**, dans un mode personnalisé nommé **GameDev Agent** (slug `gamedev-agent`). Ce mode est défini dans `C:\Users\Quentin\.bob\settings\custom_modes.yaml`.

**Rôle.** Agent de développement de jeux vidéo Unity (Python, C#, MCP, RAG, assets), décrit comme « modulaire, local-first, mesurable et sécurisé ». Il transforme une intention en langage naturel en plan de travail, n'utilise que les outils autorisés, modifie le projet (Unity, C#, Python), exécute les vérifications et présente des résultats réels. Environnement cible : Windows 11, Unity, Python, Git.

**Règles de travail principales** (extraites de la définition du mode) :

- Ne jamais prétendre qu'une opération a réussi sans avoir vérifié son résultat (compilation, tests, présence des fichiers, code de sortie).
- Lire le fichier avant de le modifier ; inspecter `git status` avant toute modification.
- Ne jamais inventer de noms d'outils, de schémas ou de fonctionnalités d'un serveur MCP.
- Implémenter un jalon à la fois, avec ses tests.
- Ne pas toucher à `Library/`, `Temp/`, `Logs/`.
- Sécurité et coûts : clés API uniquement par variables d'environnement, répertoires de travail restreints, confirmation avant tout appel payant ou opération lourde, estimation du coût et vérification du budget avant génération payante.
- Assets : un asset généré n'est pas prêt pour le jeu sur la seule base de la réussite de la génération. Il faut vérifier format, taille, échelle, orientation, importer avec des paramètres reproductibles, puis consigner prompt, fournisseur, licence et coût.
- Erreurs : limiter les tentatives, distinguer erreur temporaire, de configuration, de contenu ou de quota.

**Groupes d'outils autorisés :** `read`, `edit`, `execute`, `mcp`, `skill`, `todo`, `subagent`, `mode`.

**Skills associés** (dans `C:\Users\Quentin\.bob\skills\`) :

| Skill | Usage |
|---|---|
| `game-designer` | Définir ou affiner l'idée, la boucle de jeu, les règles, l'équilibrage, le GDD. |
| `csharp-developer` | Créer ou modifier des scripts C# Unity (MonoBehaviours, ScriptableObjects, outils éditeur) avec tests. |
| `debugger` | Diagnostiquer et corriger bugs, erreurs de compilation, exceptions. |
| `unity-tester` | Compiler et lancer les tests Unity Test Framework en batchmode. |
| `build-manager` | Produire un build Windows et vérifier qu'il a réellement réussi. |
| `asset-3d` | Générer, valider et cataloguer des modèles 3D `.glb`. |
| `audio-generator` | Générer, valider et cataloguer sons, musiques, ambiances. |
| `sfx-library` | Rechercher et télécharger des effets sonores CC0 sur SFXMint. |
| `blender-3d` | Modéliser ou exporter des assets 3D via Blender. |
| `cost-manager` | Estimer et journaliser les coûts avant tout appel payant. |

> Remarque : Frostbite est un jeu 2D. Les skills `asset-3d` et `blender-3d` font partie de l'agent mais n'ont pas de rôle dans les assets finaux du jeu.

### 1.2 Les serveurs MCP

Les serveurs MCP sont configurés dans `C:\Users\Quentin\.bob\settings\mcp.json`. Cinq serveurs sont déclarés.

| Serveur | Transport | Rôle | Utilisé pour Frostbite ? |
|---|---|---|---|
| `gamedev-mcp` | local (`node`, `.bob/mcp/gamedev-mcp/build/index.js`) | Outils Unity et assets : `unity_find_editor`, `unity_build_windows`, `unity_verify_build`, `asset3d_generate`, `shape3d_generate`, `asset3d_validate`, `audio_generate`, `audio_validate`, `audio_normalize`, `audio_convert_ogg`, `asset_catalog_list`. Répertoires autorisés limités au workspace (`GAMEDEV_ALLOWED_DIRS`). Chemin de ffmpeg fourni par `GAMEDEV_FFMPEG`. | Build et vérification de build, validation et normalisation audio. Les générateurs `asset3d_generate` et `audio_generate` n'ont qu'un fournisseur `mock` (cube, sinus) et ne produisent que des placeholders. |
| `sfxmint` | distant (`https://sfxmint.com/mcp`) | Bibliothèque d'effets sonores libres de droits (CC0) : recherche, sons par rôle, sets, génération. | Oui : sons du cœur battant, du signal radio, du vent et du générateur. |
| `comfyui` | local (`npx comfyui-mcp`, `COMFYUI_URL=http://127.0.0.1:8188`) | Pilote un ComfyUI local : génération d'image, d'audio, workflows, modèles. | Oui : sprites, portraits et musiques. |
| `blender` | local (`uvx mcp-for-blender`, mode sûr, télémétrie désactivée) | Pilote Blender (modélisation, rendu). | Disponible, non utilisé (le jeu est en 2D). |
| `pixel-art` | local (`npx @davidkim9/pixel-art-mcp`) | Éditeur de pixel art indexé. | Disponible, non utilisé : la direction artistique n'est pas du pixel art (`ART_DIRECTION.md` §2). |

**Points de configuration notables :**

- Les outils de lecture de `sfxmint` (`search_sounds`, `get_role_sound`, `get_sound`, `get_sound_set`) et de `blender` (`get_addon_status`, `get_scene_info`, `look`) sont en `alwaysAllow`.
- Les outils payants ou à effet de bord ne sont pas pré-autorisés. La règle de `cost-manager` impose une confirmation avant tout appel payant.
- Les clés ne sont pas stockées dans `mcp.json`.

### 1.3 Ordre de priorité pour les sons

D'après `ART_DIRECTION.md` (§ audio) : bibliothèque SFXMint (CC0) en premier, puis `generate_sound` de SFXMint, puis génération audio ComfyUI. L'outil `audio_generate` de `gamedev-mcp` est réservé aux placeholders.

### 1.4 Ce que l'agent ne fait pas

- L'agent ne peut pas compiler le projet en batchmode tant que l'éditeur Unity est ouvert. Dans ce cas, la validation se fait en lisant `%LOCALAPPDATA%\Unity\Editor\Editor.log` après recompilation par l'éditeur.
- Certaines étapes restent manuelles dans Unity (voir §3.9), notamment le « cuisson » des scènes via les menus `Permafrost/…`.

---

## Partie 2 — Pipeline de génération des sprites et de la musique

### 2.1 Direction artistique

Le style choisi est une **illustration 2D peinte/vectorielle**, pas du pixel art. Un préfixe de style et un prompt négatif communs sont appliqués à chaque génération pour garder la cohérence. Les prompts par asset et la palette sont dans `ART_DIRECTION.md` §2–6.

### 2.2 Pipeline des sprites

```
Prompt (ART_DIRECTION.md)
   └─► ComfyUI (Z-Image Turbo)  ──► images brutes
          └─► BiRefNet (détourage, fond transparent)
                 └─► scripts Python Tools/*.py (recadrage, redimensionnement, animations)
                        └─► Assets/Art/Sprites/*.png
                               └─► import Unity (paramètres reproductibles)
```

**Étapes :**

1. **Génération.** Le MCP `comfyui` pilote ComfyUI avec **Z-Image Turbo**. Les images sont écrites dans le dossier de sortie de ComfyUI (`...\Comfy-Desktop\ComfyUI-Shared\output\frostbite`).
2. **Détourage.** **BiRefNet** supprime le fond et fournit un canal alpha (cité dans `SOUNDS.md`).
3. **Post-traitement Python** (dossier `Tools/`) :

   | Script | Rôle |
   |---|---|
   | `postprocess_sprites.py` | Recadrage et mise à l'échelle des sprites de personnages et d'objets. |
   | `postprocess_portraits.py` | Traitement des portraits 128×128. |
   | `postprocess_ground.py` | Traitement des textures de sol. |
   | `make_player_walk.py` | Animation de marche du joueur. |
   | `make_npc_anims.py` | Animations des PNJ. |
   | `make_player_death.py` | Animation de mort du joueur. |
   | `make_pose_maps.py` | Cartes de pose utilisées pour guider la génération. |
   | `portrait_sweep.json` | Paramètres de balayage pour les portraits. |

4. **Portraits.** 20 portraits : 4 personnages × 5 expressions (Calme, Peur, Colère, Suspicion, Innocent), 128×128, nommés `portrait_<nom>_<emotion>.png` dans `Assets/Art/Sprites/`. Ils sont affichés pendant le Conclave selon le champ `emotion_visage` renvoyé par le LLM.
5. **Assets procéduraux.** Le sol, les congères, les rochers et les clôtures ne viennent pas de ComfyUI. Ce sont des fonctions de génération de pixels dans `Assets/Scripts/Editor/FrostbiteBuilder.cs`.
6. **Fonds animés du menu et des écrans de fin.** Générés par code (`MenuBackgroundFX`, `GameOverBackgroundFX`). `BakedAssets.GetSprite` écrit les textures dans `Assets/Art/Generated/` pour qu'elles soient visibles et stables dans l'éditeur.

### 2.3 Pipeline audio

L'audio provient de trois sources, toutes tracées dans `SOUNDS.md`.

```
SFXMint (CC0)  ─┐
Synthèse numpy ─┼─► Tools/build_audio.py ─► rognage + normalisation (ffmpeg) ─► .ogg ─► Assets/Audio/
ACE-Step 1.5   ─┘     (musiques : ComfyUI)
```

**a) Effets sonores synthétisés.** `Tools/build_audio.py` génère par synthèse numpy : `sfx_chattering_teeth`, `sfx_gasp`, `sfx_footstep_snow_1/2/3`, `sfx_pickup_canister`, `sfx_drop_canister`, `sfx_refuel`, `amb_ice_creak`, `sfx_wind_gust`. Le script convertit en OGG via ffmpeg, avec rognage et normalisation.

**b) Sons SFXMint (CC0).** Originaux conservés dans `Tools/audio_raw/`, empreintes SHA256 dans `SOUNDS.md`.

| Fichier du jeu | Source SFXMint |
|---|---|
| `Heartbeat` | `horror-heartbeat-52` |
| `Signal` et `sfx_radio_call` | `walkie-talkie-02` |
| `amb_wind` | `ambience-wind-56` |
| `amb_generator_hum` | `fire-electric-hum-85` |

**c) Musiques.** Générées avec **ACE-Step 1.5** via ComfyUI. Prompt type : `dark ambient, cold atmospheric drone, sparse piano, icy textures, slow pulse, tense, polar night, no drums, loopable`.

| Fichier | Usage | Durée | Boucle |
|---|---|---|---|
| `mus_menu` | Menu principal | 60 s | oui |
| `mus_night_calm` | Nuit, carburant correct | 90 s | oui |
| `mus_night_tension` | Hypothermie critique | 90 s | oui |
| `mus_conclave` | Débat du Conclave | 90 s | oui |
| `mus_victory` | Victoire | 28 s | non |
| `mus_defeat` | Défaite | 28 s | non |

**Normalisation** (loudnorm) : −20 LUFS pour les boucles, −18 LUFS pour les jingles.

**Fichiers présents dans `Assets/Audio/` :**

- `SFX/` : `sfx_wind_gust`, `sfx_radio_call`, `Heartbeat`, `Signal`, `sfx_refuel`, `sfx_drop_canister`, `sfx_pickup_canister`, `sfx_gasp`, `sfx_chattering_teeth`, `sfx_footstep_snow_1/2/3`.
- `Ambient/` : `amb_generator_hum`, `amb_wind`, `amb_ice_creak`.
- `Music/` : les six pistes ci-dessus.

### 2.4 Licences et divulgation

- Les sons SFXMint sont sous licence CC0 mais **générés par IA**. Un jeu publié sur Steam ou itch.io doit le divulguer (rappelé dans `SOUNDS.md`).
- Les musiques ACE-Step et les images Z-Image sont aussi générées par IA. La même divulgation est à prévoir.

---

## Partie 3 — Description du jeu et fonctionnalités

### 3.1 Présentation

**Project Permafrost: Frostbite** est un jeu **Action / Survie / Déduction sociale en solo**, en **Unity 2D top-down**. Une équipe de cinq personnes est isolée par un blizzard polaire autour d'un générateur. Le joueur est l'un d'eux. Les quatre autres sont des **PNJ pilotés par un LLM local (Ollama)**. L'un des quatre est l'**imposteur** et sabote l'équipe.

### 3.2 Personnages

| Personnage | Rôle | Couleur d'identité |
|---|---|---|
| Dr. Elena Vance | Biologiste | `#66B3FF` |
| Marc « Sarge » Taylor | Sécurité | `#FF8019` |
| Sora Chen | Ingénieur | `#33E666` |
| Yuki Sato | Logistique | `#E64DCC` |
| Joueur | — | `#33A0FF` |

### 3.3 Boucle de jeu

Phases (enum `GamePhase`) : `Menu`, `Night`, `Morning`, `Conclave`, `GameOver`.

**Phase Nuit** (`NightPhaseManager`, 120 s par défaut) :

- Le **générateur** consomme du carburant. Une zone chaude l'entoure.
- Hors de la zone chaude, la température du corps baisse (hypothermie). À 0 %, le personnage meurt gelé.
- Le joueur ramasse des **jerricans** (`FuelCanister`) et ravitaille le générateur. Porter un jerrican ralentit de 40 % (multiplicateur de vitesse `0.6`).
- Le joueur peut émettre un **signal d'aide** (`F`).
- L'imposteur peut saboter (par exemple, empêcher l'équipe d'être ravitaillée).

**Phase Matin / Conclave** :

- Rapport des morts de la nuit.
- Déclarations d'ouverture de chaque PNJ.
- **Débat libre** : le joueur écrit, les PNJ répondent via le LLM.
- **Vote** déclenché par le joueur ; chaque PNJ justifie son bulletin (texte généré).
- **Bannissement** à la majorité. En cas d'égalité, personne n'est banni.

### 3.4 Conditions de victoire et de défaite

D'après `GameManager.cs` :

| Résultat | Condition |
|---|---|
| **Victoire** | L'imposteur est banni. |
| **Défaite** | Le joueur est banni. |
| **Défaite** | Tous les PNJ sont morts ou gelés. |
| **Défaite** | Le générateur tombe à 0 %. |
| **Défaite** | Le joueur est gelé. |
| Nuit suivante | Un innocent est banni. |

### 3.5 Intelligence artificielle des PNJ

- **Client** : `OllamaClient` appelle l'API locale d'Ollama (`http://localhost:11434`, modèle par défaut `llama3`, configurable dans le menu).
- **Prompt** : `PromptBuilder` assemble le contexte (rôle, personnalité, secret si imposteur, mémoire).
- **Mémoire** : `NPCMemory` retient lieux visités, jerricans lâchés, signaux entendus et cadavres vus. Ces faits sont injectés dans le prompt.
- **Réponse** : le LLM renvoie du JSON, lu par `NPCResponseParser`, avec les champs `dialogue_public`, `emotion_visage`, `accusation_cible`, `intention_vote`, `pensee_secrete`.
- **Visage** : `emotion_visage` choisit l'un des cinq portraits (Calme, Peur, Colère, Suspicion, Innocent).

### 3.6 Fonctionnalités notables

- **Météo et ambiance** : rafales de blizzard (`BlizzardController`), neige (`SnowFX`), traces de pas (`Footprints`), givre sur l'écran (`FrostOverlay`), visuel de zone chaude (`WarmZoneVisual`).
- **Brouillard de guerre / vision** : `VisionCulling` pour les PNJ, éclairage 2D via URP.
- **Menu principal** : fond animé, boutons stylés, lore des quatre membres d'équipage, écran **Comment jouer**, écran **Crédits**, configuration de l'IA (Ollama).
- **Paramètres** : audio, graphismes, touches (`SettingsPanel`, `SettingsManager`, `KeyBindings`).
- **Pause** : `PauseMenu`.
- **Localisation** : français et anglais (`Loc`, `LocalizedText`).
- **Écrans de fin animés** (`GameOver_Win`, `GameOver_Lose`) : fond animé (`GameOverBackgroundFX`) et animation d'intro en plus du panneau. Victoire : flash doré et halo sur le titre. Défaite : fondu rouge. En cas de bannissement du joueur, les bulletins de vote sont affichés.
- **Audio dynamique** : `AudioManager` et `AmbientSoundController` pilotent musiques et ambiances selon la phase et l'état (carburant, hypothermie).

### 3.7 Contrôles

| Touche | Action |
|---|---|
| WASD / Flèches | Déplacement |
| `E` | Ramasser un jerrican, le lâcher, ravitailler le générateur |
| `F` | Émettre un signal d'aide |

Les touches sont reconfigurables dans les paramètres.

### 3.8 Architecture du code

Scripts dans `Assets/Scripts/` :

| Dossier | Contenu |
|---|---|
| `Core` | `GameManager`, `EventBus`, `SceneLoader`, `CharacterData`, `CharacterRoster`, `Loc`, `KeyBindings`, `SettingsManager`, `MapObstacle`, `BakedAssets` |
| `Player` | `PlayerController`, `BodyTemperature`, `Inventory`, `CameraFollow2D` |
| `NPC` | `NPCController`, `NPCMemory`, `NPCSpawner`, `VisionCulling` |
| `Generator` | `GeneratorController`, `FuelZone`, `FuelCanisterSpawner` |
| `Items` | `FuelCanister` |
| `Signals` | `SignalSystem` |
| `AI` | `OllamaClient`, `PromptBuilder`, `NPCResponseParser` |
| `GamePhase` | `NightPhaseManager`, `ConclaveManager`, `ConclaveDataStore`, `ConclaveModels` |
| `UI` | menu, HUD, Conclave, lore, Comment jouer, Crédits, config Ollama, paramètres, pause, GameOver |
| `Weather` | `BlizzardController`, `SnowFX`, `Footprints`, `FrostOverlay`, `WarmZoneVisual` |
| `Audio` | `AudioManager`, `AmbientSoundController` |
| `Editor` | `FrostbiteBuilder` (génère prefabs, assets et scènes), `CharacterAssetCreator` |

**Communication par événements (`EventBus`)** :

```
FuelChangedEvent              → HUDManager (barre carburant)
FuelZoneRadiusChangedEvent    → FuelZone (rayon de chaleur)
PlayerTemperatureChangedEvent → HUDManager (barre hypothermie)
CharacterFrozenEvent          → GameManager (enregistrement des morts)
FuelDroppedEvent              → NPCController (réaction des PNJ)
SignalBroadcastEvent          → NPCController (réponse aux signaux)
NightEndedEvent               → NightPhaseManager (transition vers le Conclave)
GameOverEvent                 → GameManager / SceneLoader (victoire ou défaite)
```

**Scènes** : `MainMenu`, `Game`, `GameOver_Win`, `GameOver_Lose` (et `Conclave` selon le README).

**Générateur de scènes.** `FrostbiteBuilder` crée prefabs, assets et scènes par code. Menus Unity :

- `Permafrost/Build Entire Game`
- `Permafrost/Bake MainMenu Scene`
- `Permafrost/Bake GameOver Scenes (fond animé)`

### 3.9 Installation et lancement

**Prérequis :**

- **Unity** : le projet est enregistré avec la version `6000.4.10f1` (`ProjectSettings/ProjectVersion.txt`). Le `README.md` mentionne « 2022.3 LTS ou supérieur » : c'est une indication historique, la version de référence est celle du projet.
- **Packages** (`Packages/manifest.json`) : URP 17.4.0, Input System 1.19.0, Newtonsoft Json 3.2.2, UGUI 2.0.0, Test Framework 1.6.0, outils 2D (animation, tilemap, sprite shape…), **NavMeshPlus** (`com.h8man.2d.navmeshplus`, via GitHub).
- **Ollama** installé localement :

  ```
  ollama pull llama3
  ollama serve
  ```

**Lancement :**

1. Ouvrir le projet dans Unity.
2. Utiliser `Permafrost/Build Entire Game` si les scènes doivent être régénérées.
3. Utiliser `Permafrost/Bake GameOver Scenes (fond animé)` pour intégrer le fond animé et l'animation d'intro dans les scènes `GameOver_Win` et `GameOver_Lose`.
4. Ouvrir `MainMenu.unity`.
5. Dans « Configuration de l'IA », saisir `http://localhost:11434` et le modèle (`llama3`).
6. Cliquer sur « Nouvelle Expédition ».

### 3.10 Points à vérifier

- La « cuisson » des scènes de fin (`Permafrost/Bake GameOver Scenes (fond animé)`) et un test en Play, y compris le chemin de défaite par vote avec bulletins, sont à faire dans Unity (`gameover-fx-plan.md`, sous-tâche 5). Le code compile sans erreur `CS` dans l'éditeur.
- Le GDD (`Permafrost.txt`) indique un ralentissement de 35 à 50 % lors du transport. Le code utilise 40 % (`FuelCanister.speedPenaltyMultiplier = 0.6`).
- La liste exacte des scènes (présence de `Conclave.unity` comme scène séparée) est à confirmer dans *Build Settings*.
