![image](https://github.com/Bellavista/Tuya-Local-Honeygaridan-S56/assets/46230198/9c26d9e7-2490-4b3c-8243-677beea1bb7b)

type: entities
entities:
  - entity: sensor.honeyguaridan_s56_battery_level
    name: LIVELLO BATTERIA
  - entity: sensor.honeyguaridan_s56_error_code
    name: CODICE ERRORE
  - type: custom:fold-entity-row
    sync_issues: ignore
    padding: 2
    style:
      .: |
        #measure > div:nth-child(n+1) {
          margin-left: 0px;
          margin-right: 0px;
          margin-top: -5px;
          margin-bottom: 0px;
         }
    head:
      type: section
      label: IMPOSTAZIONI
    entities:
      - entity: number.honeyguaridan_s56_manual_feeding
        name: NUMERO DOSI
      - entity: number.honeyguaridan_s56_meal_log
        name: ULTIMA DOSE
        secondary_info: last-updated
      - entity: number.honeyguaridan_s56_vocal_message
        name: RIPETIZIONE MESSAGGI
      - entity: switch.honeyguaridan_s56_slow_feeding
        name: PAUSA TRA SOMMINISTRAZIONI
      - entity: switch.honeyguaridan_s56_hour_12_24
        name: ORARIO 12/24
      - entity: select.honeyguaridan_s56_app_style
        name: STILE APP
  - type: custom:fold-entity-row
    sync_issues: ignore
    padding: 2
    style:
      .: |
        #measure > div:nth-child(n+1) {
          margin-left: 0px;
          margin-right: 0px;
          margin-top: -5px;
          margin-bottom: 0px;
         }
    head:
      type: section
      label: CODICI PLANNING
    entities:
      - entity: sensor.honeyguaridan_s56_planning
        name: DA APP
        secondary_info: last-changed
      - entity: sensor.gatti_meal_plan_to_app
        name: DA LOCALE
        secondary_info: last-changed
title: INFO DISTRIBUTORE
show_header_toggle: false
