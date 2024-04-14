Welcome to the Tuya-Local-Honeygaridan-S56 wiki!<br>
I have a connection from homeassitent-->app-->homeassitent<br>
I worked several months to get this, now is difficult resume quick, be patient!<br>
I'm a beginner! You will probably find strange solutions, but it works!

COMNICATION HOMEASISTANT TO APP
***
Value exsample code inside there are these information <br>
"value": "DAABAQweAgENAAQBDR4DAQ4ABAEOHgYB"<br>
Plan 1: 00001100 00000000 00000001 00000001 --> 12:00 1 meal portion yes planned<br>
Plan 2: 00001100 00011110 00000010 00000001 --> 12:30 2 meal portion yes planned<br>
Plan 3: 00001101 00000000 00000011 00000000 --> 13:00 3 meal portion no planned<br>
Plan 4: 00001101 00011110 00000100 00000001 --> 13:30 4 meal portion yes planned<br>
Plan 5: 00001110 00000000 00000101 00000001 --> 14:00 5 meal portion yes planned<br>
Plan 6: 00001110 00011110 00000110 00000001 --> 14:30 6 meal portion yes planned<br>

***

![image](https://github.com/Bellavista/Tuya-Local-Honeygaridan-S56/assets/46230198/3159d158-d04c-496b-a456-09e64d340b12)

***


***
to do this i created for each timer 3 entity
* input_datetime<br>
![image](https://github.com/Bellavista/Tuya-Local-Honeygaridan-S56/assets/46230198/95c72362-44ef-44cf-a2e7-b3d7dd16f4e1)
* input_boolean<br>
![image](https://github.com/Bellavista/Tuya-Local-Honeygaridan-S56/assets/46230198/1e32a685-0be9-41b9-a7f5-08f507571e81)
* input_number<br>
![image](https://github.com/Bellavista/Tuya-Local-Honeygaridan-S56/assets/46230198/db48e401-2356-46b1-807b-a509c97b0585)

This is a sensor to convert the entity in code
```
template:
  - sensor:
      - name: gatti meal plan to app
        icon: mdi:calendar-text-outline
        state: >-
          {% set timer_1_hh = state_attr('input_datetime.gatti_timer_1', "hour") |int %}
          {% set timer_1_mm = state_attr('input_datetime.gatti_timer_1', "minute") |int %}
          {% set timer_1_meal = states('input_number.gatti_timer_1_porzione_cibo') |round (0) %}
          {% set timer_1_enable = iif(is_state('input_boolean.gatti_timer_1_attiva', 'on'), "01", "00") |int %}
          {% set timer_2_hh = state_attr('input_datetime.gatti_timer_2', "hour") |int %}
          {% set timer_2_mm = state_attr('input_datetime.gatti_timer_2', "minute") |int %}
          {% set timer_2_meal = states('input_number.gatti_timer_2_porzione_cibo') |round (0) %}
          {% set timer_2_enable = iif(is_state('input_boolean.gatti_timer_2_attiva', 'on'), "01", "00") |int %}
          {% set timer_3_hh = state_attr('input_datetime.gatti_timer_3', "hour") |int %}
          {% set timer_3_mm = state_attr('input_datetime.gatti_timer_3', "minute") |int %}
          {% set timer_3_meal = states('input_number.gatti_timer_3_porzione_cibo') |round (0) %}
          {% set timer_3_enable = iif(is_state('input_boolean.gatti_timer_3_attiva', 'on'), "01", "00") |int %}
          {% set timer_4_hh = state_attr('input_datetime.gatti_timer_4', "hour") |int %}
          {% set timer_4_mm = state_attr('input_datetime.gatti_timer_4', "minute") |int %}
          {% set timer_4_meal = states('input_number.gatti_timer_4_porzione_cibo') |round (0) %}
          {% set timer_4_enable = iif(is_state('input_boolean.gatti_timer_4_attiva', 'on'), "01", "00") |int %}
          {% set timer_5_hh = state_attr('input_datetime.gatti_timer_5', "hour") |int %}
          {% set timer_5_mm = state_attr('input_datetime.gatti_timer_5', "minute") |int %}
          {% set timer_5_meal = states('input_number.gatti_timer_5_porzione_cibo') |round (0) %}
          {% set timer_5_enable = iif(is_state('input_boolean.gatti_timer_5_attiva', 'on'), "01", "00") |int %}
          {% set timer_6_hh = state_attr('input_datetime.gatti_timer_6', "hour") |int %}
          {% set timer_6_mm = state_attr('input_datetime.gatti_timer_6', "minute") |int %}
          {% set timer_6_meal = states('input_number.gatti_timer_6_porzione_cibo') |round (0) %}
          {% set timer_6_enable = iif(is_state('input_boolean.gatti_timer_6_attiva', 'on'), "01", "00") |int %}
          {% set value_to_app = [timer_1_hh, timer_1_mm, timer_1_meal, timer_1_enable,
              timer_2_hh, timer_2_mm, timer_2_meal, timer_2_enable,
              timer_3_hh, timer_3_mm, timer_3_meal, timer_3_enable,
              timer_4_hh, timer_4_mm, timer_4_meal, timer_4_enable,
              timer_5_hh, timer_5_mm, timer_5_meal, timer_5_enable,
              timer_6_hh, timer_6_mm, timer_6_meal, timer_6_enable] |list %}
          {% if value_to_app | select('in', ['unavailable','unknown', none]) | list | count > 0 -%}
            "UNAVALAIBLE"
          {% else %}
          {% set ns = namespace(x="") %}
          {% for b in value_to_app %}
            {% set ns.x = ns.x + pack(b, '=B').decode() %}
          {% endfor %}
          {{ ns.x | base64_encode }}
          {% endif %}
```
the sensor is sended to device whith node red, the flow is here<br>
![image](https://github.com/Bellavista/Tuya-Local-Honeygaridan-S56/assets/46230198/a68a3384-24cb-4a2b-bc07-900d9b95c448)
![image](https://github.com/Bellavista/Tuya-Local-Honeygaridan-S56/assets/46230198/1700d141-86fe-4b3f-959f-d0edfccfb2b1)


COMNICATION APP TO HOMEASITANT
.... 
....
.....