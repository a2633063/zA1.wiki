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
fan:
  - platform: mqtt
    name: 'za1_MACMAC'
    unique_id: za1_MACMAC
    state_topic: "device/za1/MACMAC/state"
    command_topic: "device/za1/MACMAC/set"
    state_value_template: >
      {%- if value_json.on == 0 -%}
        {"mac":"MACMAC","on":0}
      {%- else -%}
        {"mac":"MACMAC","on":1}
      {%- endif -%}
    speed_state_topic: "device/za1/MACMAC/state"
    speed_command_topic: "device/za1/MACMAC/set"
    speed_value_template: >
      {%- if value_json.speed < 25 -%}
        {"mac":"MACMAC","speed":10}
      {%- elif value_json.speed < 75  -%}
        {"mac":"MACMAC","speed":50}
      {%- else  -%}
        {"mac":"MACMAC","speed":100}
      {%- endif -%}
    qos: 0
    payload_on: '{"mac":"MACMAC","on":1}'
    payload_off: '{"mac":"MACMAC","on":0}'
    payload_low_speed: '{"mac":"MACMAC","speed":10}'
    payload_medium_speed: '{"mac":"MACMAC","speed":50}'
    payload_high_speed: '{"mac":"MACMAC","speed":100}'
    speeds:
      - low
      - medium
      - high
      - '{"mac":"MACMAC","speed":10}'
      - '{"mac":"MACMAC","speed":20}'
      - '{"mac":"MACMAC","speed":30}'
      - '{"mac":"MACMAC","speed":40}'
      - '{"mac":"MACMAC","speed":50}'
      - '{"mac":"MACMAC","speed":60}'
      - '{"mac":"MACMAC","speed":70}'
      - '{"mac":"MACMAC","speed":80}'
      - '{"mac":"MACMAC","speed":90}'
      - '{"mac":"MACMAC","speed":100}'
          
homeassistant:
  customize:
    fan.za1_MACMAC:
      friendly_name: zA1空气净化器

```

