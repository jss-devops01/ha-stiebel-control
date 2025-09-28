# ESPHome Stiebel Eltron Heat Pump Control

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![ESPHome](https://img.shields.io/badge/ESPHome-2025.x-blue)](https://esphome.io/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Integration-orange)](https://www.home-assistant.io/)

An ESPHome-based solution for monitoring and controlling Stiebel Eltron heat pumps via CAN bus interface. This project enables real-time monitoring of temperatures, pressures, flow rates, energy consumption, and system status through Home Assistant.

## ✨ Features

- **Real-time Monitoring**: Temperature sensors, pressure gauges, flow rates, and energy consumption
- **System Status**: Monitor heat pump operation modes, errors, and system health
- **Energy Analytics**: Track electricity consumption and heat yield for heating and domestic hot water (DHW)
- **COP Calculation**: Automatic Coefficient of Performance calculations for efficiency monitoring
- **Multi-Zone Support**: Support for multiple heating circuits (HK1, HK2, basement)
- **Web Interface**: Built-in web server for direct device access
- **Home Assistant Integration**: Full integration with HA for automation and dashboards

## 🏠 Supported Heat Pump Models

This configuration has been tested with:
- **Stiebel Eltron WPL 13 E (2013)**
  - WPM3i software version 391-08
  - FEK software version 416-02

Other Stiebel Eltron heat pumps with CAN bus interface should work with potential configuration adjustments.

## 📊 Monitored Parameters

### Temperature Sensors
- Outside temperature
- Flow and return temperatures (multiple circuits)
- Storage tank temperature
- Buffer tank temperature
- Hot gas temperature
- Room temperatures (multiple zones)

### Pressure & Flow
- Circuit pressure
- Source pressure  
- Flow rate (with proper scaling)

### Energy Monitoring
- Daily electricity consumption (heating & DHW)
- Daily heat yield (heating & DHW)
- Cumulative energy totals (kWh & MWh)
- Real-time COP calculations

### System Status
- Operating modes
- Error codes and fatal errors
- System health indicators

## 🔧 Hardware Requirements

### ESP32 Board
- **ESP32-C6 DevKit M-1** (as configured)
- Or any ESP32 board with CAN support
- Minimum 4MB flash memory

### CAN Bus Interface
- **SN65HVD230 CAN Transceiver** or **MCP2515 CAN Controller**
- CAN bus connection to heat pump

### Wiring
```
ESP32-C6          CAN Transceiver
GPIO4   --------> CAN_RX (Pin 4)
GPIO5   --------> CAN_TX (Pin 1)
3.3V    --------> VCC (Pin 8)
GND     --------> GND (Pin 2)

CAN Transceiver   Heat Pump CAN Bus
CAN_H (Pin 7) --> CAN_H
CAN_L (Pin 6) --> CAN_L
```

## 📋 Installation

### 1. ESPHome Setup

1. **Create new ESPHome project** named `heatingpump`
2. **Copy project files**:
   ```
   /config/esphome/
   ├── heatingpump.yaml          # Main ESPHome configuration
   ├── secrets.yaml              # WiFi credentials
   └── stiebeltools/              # Heat pump communication library
       ├── ElsterTable.h          # Parameter definitions
       ├── KElsterTable.h/.cpp    # Parameter processing
       ├── NUtils.h/.cpp          # Utility functions
       ├── NTypes.h               # Type definitions
       └── heatingpump.h          # CAN communication logic
   ```

3. **Configure secrets.yaml**:
   ```yaml
   wifi_ssid: "Your_WiFi_Network"
   wifi_password: "Your_WiFi_Password"
   ```

4. **Adjust hardware configuration** in `heatingpump.yaml`:
   ```yaml
   canbus:
   - platform: esp32_can
     id: my_can
     tx_pin: GPIO5  # Adjust to your wiring
     rx_pin: GPIO4  # Adjust to your wiring
     can_id: 0x680
     use_extended_id: false
     bit_rate: 20kbps
   ```

### 2. CAN ID Configuration

The system communicates with different heat pump components via specific CAN IDs:

| Component | CAN ID | Read ID | Write ID | Description |
|-----------|--------|---------|----------|-------------|
| PUMP      | 0x180  | 0x3100  | 0x3000   | Heat pump main unit |
| FE7X      | 0x301  | 0x6101  | -        | Remote control (listen only) |
| FEK       | 0x302  | 0x6102  | -        | Room control unit |
| MANAGER   | 0x480  | 0x9100  | 0x9000   | System manager |
| FE7       | 0x602  | 0xC102  | -        | Additional controller |

**Note**: These IDs may need adjustment for your specific heat pump model.

### 3. Deploy to ESP32

1. **Compile and upload** using ESPHome:
   ```bash
   esphome run heatingpump.yaml
   ```

2. **Monitor logs** for successful CAN communication:
   ```
   [INFO][processCanMessage()]: OUTSIDE_TEMP: 13.2 (et_dec_val) [raw: 132]
   [INFO][processCanMessage()]: CIRCUIT_PRESSURE: 1.85 (et_cent_val) [raw: 185]
   ```

## 🏡 Home Assistant Integration

### Automatic Discovery
Once deployed, the ESP32 will automatically appear in Home Assistant with all configured sensors.

### Manual Configuration
Add to your `configuration.yaml`:
```yaml
homeassistant:
  packages: !include_dir_named packages
```

Create package file `/config/packages/ha_stiebel_control.yaml` with sensor customizations and automations.

## 📈 Dashboard Setup

### Required HACS Components
- [ApexCharts Card](https://github.com/RomRider/apexcharts-card)
- [Mushroom Cards](https://github.com/piitaya/lovelace-mushroom)

### Sample Dashboard Cards
```yaml
# Temperature Monitoring
type: custom:apexcharts-card
header:
  title: Heat Pump Temperatures
series:
  - entity: sensor.outside_temp
    name: Outside
  - entity: sensor.flow_internal_temp_hk1
    name: Flow Temperature
  - entity: sensor.return_flow_internal_temp
    name: Return Temperature

# COP Monitoring  
type: custom:mushroom-gauge-card
entity: sensor.total_cop_value
name: Total COP
```

## 🔧 Troubleshooting

### Common Issues

1. **No CAN Communication**
   - Check wiring connections
   - Verify CAN IDs match your heat pump
   - Ensure correct bit rate (typically 20kbps)

2. **Wrong Sensor Values**
   - Check ElsterTable.h for correct parameter scaling
   - Verify byte order in processCanMessage function
   - Monitor debug logs for raw values

3. **Missing Sensors**
   - Some parameters may not be available on all models
   - Check heat pump documentation for supported features

### Debug Mode
Enable debug logging in `heatingpump.yaml`:
```yaml
logger:
  level: DEBUG
```

### Raw CAN Message Analysis
Monitor raw CAN messages:
```cpp
ESP_LOGI("CAN", "ID: 0x%03x, Data: %02x %02x %02x %02x %02x %02x %02x", 
         can_id, data[0], data[1], data[2], data[3], data[4], data[5], data[6]);
```

## 🤝 Contributing

This project is based on the excellent work from:
- [bullitt186/ha-stiebel-control](https://github.com/bullitt186/ha-stiebel-control) - Original project
- [roberreiters](https://community.home-assistant.io/t/configured-my-esphome-with-mcp2515-can-bus-for-stiebel-eltron-heating-pump/366053) - Home Assistant community
- [Jürg Müller](http://juerg5524.ch/list_data.php) - CAN protocol analysis

**This fork**: [jss-devops01/ha-stiebel-control](https://github.com/jss-devops01/ha-stiebel-control) - Enhanced ESPHome implementation

### How to Contribute
1. Fork the project
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

### Reporting Issues
- Include your heat pump model and software versions
- Provide ESPHome logs showing the issue
- Include your configuration (with secrets removed)

## 📄 License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](https://www.gnu.org/licenses/gpl-3.0.en.html) file for details.

## ⚠️ Disclaimer

This project is not affiliated with Stiebel Eltron. Use at your own risk. Modifying your heat pump system may void warranty and could potentially damage equipment. Always consult with a qualified technician before making modifications.

## 🔗 Related Projects

- [ESPHome](https://esphome.io/) - The platform this project is built on
- [Home Assistant](https://www.home-assistant.io/) - Home automation platform
- [Original ha-stiebel-control](https://github.com/bullitt186/ha-stiebel-control) - Source project

## 📞 Support

- **GitHub Issues**: [Report bugs and request features](https://github.com/jss-devops01/ha-stiebel-control/issues)
- **Original Project**: [bullitt186/ha-stiebel-control](https://github.com/bullitt186/ha-stiebel-control/issues)
- **Home Assistant Community**: [Discussion forum](https://community.home-assistant.io/)
- **ESPHome Discord**: [Real-time support](https://discord.gg/KhAMKrd)

---

**Made with ❤️ for the Home Assistant and ESPHome community**
