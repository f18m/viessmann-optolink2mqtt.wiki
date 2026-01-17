This is a working configuration for 

**VITOCAL 200S AWB AC201.B07 heat pump**



```
logging:
  level: INFO

optolink:
  serial_port: '/dev/ttyUSB0'     # Serial port for Optolink device (mandatory, default: '/dev/ttyUSB0')
  show_received_bytes: False      # Useful for debugging purposes only

mqtt:
  broker:
    host:  <REDACTED>
    port: 1883
    username: <REDACTED>
    password:  <REDACTED>
  
  clientid: optolink2mqtt
  qos: 0
  retain: false
  reconnect_period_sec: 5
  request_topic: "optolink2mqtt/request/"
  ha_discovery: 
    enabled: true
    topic: homeassistant
    device_name: vitocal



# 
# Registers
#
registers_poll_list:

  - name: external_temperature
    sampling_period_seconds: 10
    register: 0x0101
    length: 2
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "External Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"


  #
  # HEATING CIRCUIT 1 REGISTERS
  #

  - name: heating_circuit_1_mode
    sampling_period_seconds: 20
    register: 0xB000
    length: 1
    scale_factor: 1
    signed: false
    enum:
      0: "Off"
      1: "DHW only"
      2: "Heating/Cooling/DHW (time program)"
      4: "Permanently reduced"
      5: "Permanently normal"
      6: "Normal/Off (time program)"
      7: "Cooling only"
    ha_discovery:
      name: "Heating Circuit 1 Mode"
      platform: sensor
      device_class: enum
  - name: hc1_requested_temperature
    sampling_period_seconds: 20
    register: 0xA406
    length: 2
    scale_factor: 0.01
    signed: false
    ha_discovery:
      name: "Heating Circuit 1 Requested Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"
  - name: hc1_normal_temperature
    sampling_period_seconds: 20
    register: 0x2000
    length: 2
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "Heating Circuit 1 Normal Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"
  - name: hc1_reduced_temperature
    sampling_period_seconds: 20
    register: 0x2001
    length: 2
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "Heating Circuit 1 Reduced Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"
  - name: hc1_party_temperature
    sampling_period_seconds: 20
    register: 0x2022
    length: 2
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "Heating Circuit 1 Party Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"
  - name: hc1_supply_temperature
    sampling_period_seconds: 20
    register: 0x010A
    length: 2
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "Heating Circuit 1 Supply Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"
  - name: hc1_supply_target_temperature
    sampling_period_seconds: 20
    register: 0x1800
    length: 2
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "Heating Circuit 1 Supply Target Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"


  - name: hc1_pump
    sampling_period_seconds: 20
    register: 0x048D
    length: 1
    scale_factor: 1
    signed: false
    ha_discovery:
      name: "Heating Circuit 1 Pump"
      platform: binary_sensor
      device_class: running
      payload_on: "1"
      payload_off: "0"

  - name: hc1_heating_curve_slope
    sampling_period_seconds: 20
    register: 0x2007
    length: 2
    scale_factor: 0.1
    signed: true
    ha_discovery:
      name: "Heating Circuit 1 Curve Slope"
      platform: sensor
      #device_class: none
  - name: hc1_heating_curve_offset
    sampling_period_seconds: 20
    register: 0x2006
    length: 2
    scale_factor: 0.1
    signed: true
    ha_discovery:
      name: "Heating Circuit 1 Curve Offset"
      platform: sensor
      #device_class: none

  #
  # Secondary circuit registers
  #
  - name: sec_pump
    sampling_period_seconds: 20
    register: 0x0484
    length: 1
    scale_factor: 1
    signed: false
    ha_discovery:
      name: "Secondary Circuit Pump"
      platform: binary_sensor
      device_class: running
      payload_on: "1"
      payload_off: "0"
  - name: sec_pump_rpm
    sampling_period_seconds: 20
    register: 0xB421
    length: 2
    scale_factor: 1
    signed: false
    ha_discovery:
      name: "Secondary Circuit Pump RPM"
      platform: sensor
      #device_class: none
  - name: sec_temperature_return
    sampling_period_seconds: 20
    register: 0xB403
    length: 3
    scale_factor: 0.1
    signed: true
    byte_filter: "b:0:1"  # of the 3 bytes, consider only the first two bytes
    ha_discovery:
      name: "Secondary Circuit Return Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"
  - name: sec_temperature_supply
    sampling_period_seconds: 20
    register: 0xB402
    length: 3
    scale_factor: 0.1
    signed: true
    byte_filter: "b:0:1"  # of the 3 bytes, consider only the first two bytes
    ha_discovery:
      name: "Secondary Circuit Supply Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"


  #
  # COMPRESSOR REGISTERS
  #

  - name: compressor_load_class_1_hours
    sampling_period_seconds: 3600
    register: 0x1620
    length: 2
    scale_factor: 1
    signed: false
    ha_discovery:
      name: "Compressor Load Class 1 Hours"
      platform: sensor
      device_class: duration
      unit_of_measurement: "h"
  - name: compressor_load_class_2_hours
    sampling_period_seconds: 3600
    register: 0x1622
    length: 2
    scale_factor: 1
    signed: false
    ha_discovery:
      name: "Compressor Load Class 2 Hours"
      platform: sensor
      device_class: duration
      unit_of_measurement: "h"
  - name: compressor_load_class_3_hours
    sampling_period_seconds: 3600
    register: 0x1624
    length: 2
    scale_factor: 1
    signed: false
    ha_discovery:
      name: "Compressor Load Class 3 Hours"
      platform: sensor
      device_class: duration
      unit_of_measurement: "h"
  - name: compressor_load_class_4_hours
    sampling_period_seconds: 3600
    register: 0x1626
    length: 2
    scale_factor: 1
    signed: false
    ha_discovery:
      name: "Compressor Load Class 4 Hours"
      platform: sensor
      device_class: duration
      unit_of_measurement: "h"
  - name: compressor_load_class_5_hours
    sampling_period_seconds: 3600
    register: 0x1628
    length: 2
    scale_factor: 1
    signed: false
    ha_discovery:
      name: "Compressor Load Class 5 Hours"
      platform: sensor
      device_class: duration
      unit_of_measurement: "h"
  - name: compressor_working_hours
    sampling_period_seconds: 3600
    register: 0x0580
    length: 4
    scale_factor: 2.7777778e-4
    signed: false
    ha_discovery:
      name: "Compressor Working Hours"
      platform: sensor
      device_class: duration
      unit_of_measurement: "h"
  - name: compressor_electric_energy_kwh
    sampling_period_seconds: 3600
    register: 0x1660
    length: 4
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "Compressor Electric Energy kWh"
      platform: sensor
      device_class: energy
      unit_of_measurement: "kWh"

  # 
  # DOMESTIC HOT WATER (DHW) REGISTERS
  #
  - name: dhw_electric_energy_kwh
    sampling_period_seconds: 600
    register: 0x1670
    length: 4
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "Domestic Hot Water Electric Energy kWh"
      platform: sensor
      device_class: energy
      unit_of_measurement: "kWh"
  - name: dhw_temperature_top
    sampling_period_seconds: 20
    register: 0x01CD
    length: 3
    scale_factor: 0.1
    byte_filter: "b:0:1"  # of the 3 bytes, consider only the first two bytes
    signed: true
    ha_discovery:
      name: "Domestic Hot Water Top Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"
  - name: dhw_temperature_set
    sampling_period_seconds: 600
    register: 0x6000
    length: 2
    scale_factor: 0.1
    signed: false
    ha_discovery:
      name: "Domestic Hot Water Set Temperature"
      platform: sensor
      device_class: temperature
      unit_of_measurement: "°C"
```