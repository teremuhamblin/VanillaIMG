# a7y18lte-TrebleDroid

GSI TrebleDroid (version **vndklite-vanilla**, utilisant le kernel propre à l'appareil) + kernel personnalisé pour le **Samsung Galaxy A7 (2018) — SM-A750GN / a7y18lte** (les variantes SM-A750F/FN/G/N/C partagent le même matériel).

Les fichiers volumineux sont stockés avec **Git LFS** — il faut exécuter `git lfs install` avant de cloner ou de tirer (pull) le dépôt.

## Contenu

| Fichier | Source | Remarques |
|---|---|---|
| `rom/system-td-arm64-ab-vndklite-vanilla.img.xz` | [TrebleDroid/treble_experimentations](https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250117) (tag `ci-20250117`, Android 15) | GSI arm64 A/B vndklite vanilla, environ 655 Mo compressé en `.xz` |
| `kernel/boot.img` | [Hari-Pi/kernel_samsung_a7y18lte](https://github.com/Hari-Pi/kernel_samsung_a7y18lte/releases/tag/8570639315) (release `8570639315`) | Kernel personnalisé, à flasher sur la partition `boot` |

Ressources de référence (recovery TWRP/PBRP, désactivation de dm-verity/force-encrypt, ROM stock dé-googlisée, guides détaillés) :
👉 [https://github.com/Hari-Pi/a7y18lte-Resources](https://github.com/Hari-Pi/a7y18lte-Resources)

## Installation (résumé d'après le guide de Hari-Pi)

> ⚠️ **Sauvegardez toutes vos données avant de flasher.** Ces étapes peuvent entraîner une perte de données et peuvent annuler la garantie.

### Cas 1 : L'appareil tourne sous OneUI stock

1. Mettez à jour le firmware de l'appareil vers la dernière version (voir [samfw.com](https://samfw.com/)).
2. Flashez la ROM stock dé-googlisée (si nécessaire) — voir le dépôt de référence ci-dessus.
3. Accédez au mode recovery (appareil éteint : maintenez **Power + Volume Up** ; ou maintenez **Power + Volume Down** puis passez à **Power + Volume Up** lorsque l'écran s'éteint).
4. Flashez **disable dm-verity/force-encrypt** depuis le dépôt de référence.
5. Flashez le GSI + le kernel en suivant les étapes communes ci-dessous.

### Cas 2 : L'appareil tourne sous LineageOS 18.1 (déjà un GSI/Treble) ← votre cas

Pas besoin de revenir au stock. Il suffit de :

1. Accéder au recovery (TWRP) : appareil éteint, maintenez **Power + Volume Up**.
2. Flashez `kernel/boot.img` sur la partition **Boot** (recovery → Install → Install Image, ou `fastboot flash boot kernel/boot.img`). Le nouveau kernel est nécessaire pour le GSI Android 15.
3. Flashez le nouveau GSI sur **System** (étapes 5–6 ci-dessous).
4. **Wipe → Factory Reset (Format Data)** — obligatoire lors du passage d'Android 11 à Android 15 afin d'éviter un bootloop dû aux différences de chiffrement/data.
5. Redémarrez le système.

### Étapes communes (flash du GSI)

1. Extrayez la ROM : `xz -d rom/system-td-arm64-ab-vndklite-vanilla.img.xz` → vous obtenez le fichier `system-td-arm64-ab-vndklite-vanilla.img`.
2. Dans le recovery, choisissez **Install** → sélectionnez le fichier `.img` → choisissez la partition **System** pour le flash.
3. (Si ce n'est pas déjà fait ci-dessus) Flashez `kernel/boot.img` sur la partition **Boot**.
4. Redémarrez le système. Le premier démarrage peut être long.

## Remarques

- La version `vndklite` nécessite le kernel de l'appareil (étape 7) — si l'appareil photo ou le lecteur d'empreintes digitales ne fonctionnent pas, cela vient du kernel ; flashez alors le bon fichier `boot.img` fourni.
- Le curseur de luminosité peut être défectueux sur les GSI Android 11+ : allez dans **Settings → PHH Treble Settings → Misc Features → Backlight** et activez les options de rétroéclairage (backlight).
- La dernière version de Magisk sur a7y18lte doit être mise à niveau via l'application (voir les détails dans le dépôt de référence).

## Licence / responsabilité

Utilisation à vos propres risques. Consultez le disclaimer dans le dépôt de référence.

Citations :
[1] Release android_15.0.0_r9 ci-20250117 · TrebleDroid/treble_experimentations https://github.com/TrebleDroid/treble_experimentations/releases/tag/ci-20250117

[2] GitHub - Hari-Pi/a7y18lte-Resources: This repository provides ... https://github.com/Hari-Pi/a7y18lte-Resources
