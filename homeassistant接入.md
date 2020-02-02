zA1支持接入home assistant(以下简称为ha).

## zA1设置

zA1通过MQTT服务器接入ha.通过[MQTT配置](https://github.com/a2633063/zA1/wiki/开始使用#MQTT配置)使zTC1接入ha连接的MQTT服务器即可.



## home assistant设置

1. 请将以下配置文件储存为yaml文件;
2. 使用替换功能将`MACMAC`替换为mac地址小写,如:`123456789abc`
3. 将yaml文件放入homeassistant的packages文件夹中(请注意配置文件中的packages的相关配置)

>  注意: 
>
>  步骤2中以上替换为必须要求,3中替换为可选,但必须保证name唯一性即可.
>
>  如果你对homeassistant不熟悉,请严格按照步骤执行

```
switch:
  - platform: mqtt
    name: "zA1_switch_MACMAC"
    state_topic: "device/za1/MACMAC/state"
    command_topic: "device/za1/MACMAC/set"
    payload_on: '{"mac":"MACMAC","on":1}'
    payload_off: '{"mac":"MACMAC","on":0}'
    state_on: 1
    state_off: 0
    value_template: '{{ value_json.on }}'
    optimistic: false
    qos: 1
    icon: mdi:fan

input_number:
  za1_speed_MACMAC:
    initial: 60
    min: 1
    max: 100
    step: 1
    icon: mdi:weather-windy

automation:
#获取zA1风速
  - alias: get_zA1_speed_MACMAC
    trigger:
      platform: mqtt
      topic: 'device/za1/MACMAC/state'
    action:
      - service: homeassistant.turn_off
        data:
          entity_id: automation.set_zA1_speed_MACMAC
      - service: input_number.set_value
        data_template:
          entity_id: input_number.za1_speed_MACMAC
          value: "{{ trigger.payload_json.speed }}"
#设置zA1风速
  - alias: set_zA1_speed_MACMAC
    trigger:
      platform: state
      entity_id: input_number.za1_speed_MACMAC
    action:
      - service: homeassistant.turn_on
        data:
          entity_id: automation.set_zA1_speed_MACMAC
      - service: mqtt.publish
        data_template:
          topic: 'device/za1/MACMAC/set'
          retain: false
          payload: "{\"mac\":\"MACMAC\",\"on\":1,\"speed\":{{ states('input_number.za1_speed_MACMAC') | int }}}"
#设置zA1发送风速自动化延时打开
  - alias: open_set_zA1_speed_MACMAC_delay
    trigger:
      platform: mqtt
      topic: 'device/za1/MACMAC/state'
    action:
      - delay: 00:00:00.20
      - service: homeassistant.turn_on
        data:
          entity_id: automation.set_zA1_speed_MACMAC


homeassistant:
  customize:
    switch.za1_switch_MACMAC:
      friendly_name: zA1空气净化器_MACMAC
    input_number.za1_speed_MACMAC:
      friendly_name: zA1风速_MACMAC
```

