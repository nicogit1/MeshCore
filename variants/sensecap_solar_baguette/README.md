# sensecap_solar_baguette

Variant du fork **baguette-mesh** : firmware repeater MeshCore pour le **SenseCAP Solar Node P1-Pro**.

Le matériel (broches, radio, batterie, GPS) vient de `variants/sensecap_solar`, réutilisé sans modification.
Ce dossier ne contient que ce qui est propre au fork.

## Compiler

```bash
cp variants/sensecap_solar_baguette/platformio.local.ini.example platformio.local.ini   # puis éditer
pio run -e SenseCap_Solar_baguette_repeater
# build versionné (hash git dans "ver" et dans le nom des fichiers, sortie dans out/) :
FIRMWARE_VERSION=v1.18.0-baguette.1 sh build.sh build-firmware SenseCap_Solar_baguette_repeater
```

Sorties : `.pio/build/SenseCap_Solar_baguette_repeater/firmware.uf2` (glisser sur le lecteur du bootloader
après un double appui sur reset) et `firmware.zip` (DFU nrfutil / OTA BLE via `start ota`).

## Politique de branche

- `baguette-mesh` part du tag upstream `repeater-v1.18.0`.
- Les commits utiles de `dev` upstream sont récupérés au cas par cas (`git cherry-pick -x`).
- Les secrets restent dans `platformio.local.ini` (ignoré par git).
