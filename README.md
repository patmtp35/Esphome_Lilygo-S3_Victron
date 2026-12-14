############################################################
# Esphome + Display lilygo S3 
################################
# Display Clock fork =>
# https://www.thoughtasylum.com/2023/10/29/home-assistant-enhanced-desk-clock/
######################################
# Display Victron metrers Values
######################################

Platform : LILYGO T-Display S3 (ST7789 170x320, bus parallele 8 bits)

Supported Device: All SmartSolar with VE-Direct Port (via Home Assistant)
Display Victron meters Values (somme de 2 MPPT) + graph panels Watts + Bat Volts + Panel Volts

## Version 3.1 (decembre 2026)

- Pilote ecran **natif ESPHome** `mipi_spi` (modele `T-DISPLAY-S3`) : le composant externe
  `landonr/lilygo-tdisplays3-esphome` ne compile plus avec les ESPHome recents et n'est plus utilise.
- Framework `esp-idf` + PSRAM octal (exigee par le preset `T-DISPLAY-S3`).
- `rotation: 90` (270 = affichage a l'envers).
- Temperature batterie = moyenne des 4 sondes cellules (BMS Docan), `-- °c` si aucune sonde dispo.
- Fichiers :
  - `Esphome/VicrtonDisplay.yaml` : config principale de l'afficheur
  - `Esphome/.commonv2.yaml` : partie commune (wifi, api, ota, web, time) utilisee par la V3.x
  - `Esphome/.basedisplay.yaml` : couleurs + fontes (glyphs avec `°` et accents)
  - `Esphome/.common.yaml` : ancienne partie commune, encore utilisee par `S3clock.yaml`
  - `Esphome/S3clock.yaml` : horloge, toujours sur l'ancien composant `tdisplays3` (non migree)
- Les valeurs sensibles restent en `!secret` (`secrets.yaml` non fourni) : `wifi_ssid`, `wifi_password`,
  `ota_pswd`, `ttgos3key`, `ip_ttgos3`, `ip_gateway`, `ip_dns`.
- Les `entity_id` Home Assistant (`sensor.victron_unified_*`, `sensor.total_watts_victrons`,
  `sensor.docan_temperature_cellules_*`...) sont a adapter a votre installation.

Page 1:
![image](https://github.com/patmtp35/Esphome_Lilygo-S3_Victron/assets/6410695/6b762fb9-d029-4d4c-9c11-ffd49aa61eac)

Page 2:
![image](https://github.com/patmtp35/Esphome_Lilygo-S3_Victron/assets/6410695/21c9957c-ddff-4798-b053-0d76c9ef3d39)
