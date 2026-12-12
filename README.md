# MINI PROJECT REPORT

# SMART WATER DRAINAGE SYSTEM USING STM32 MICROCONTROLLER

# ABSTRACT

The Smart Water Drainage System is an embedded system-based project designed to monitor water levels, detect possible blockages, and control drainage automatically. Conventional drainage systems may experience water overflow due to waste accumulation, debris, and heavy rainfall. Manual inspection of drainage systems may cause delays in identifying these problems.

This project presents a smart drainage monitoring system using the STM32F103C8T6 microcontroller. Two waterproof ultrasonic sensors are used to measure the upstream and downstream water levels. The sensor readings are processed by the STM32 microcontroller to identify abnormal water-level differences that may indicate a blockage. Based on the detected water level, the system can automatically control a water pump or servo-operated gate. An LCD display and buzzer provide local status information and warning alerts. An ESP8266 Wi-Fi module can also be used for optional remote monitoring.

The proposed system helps identify drainage problems at an early stage, reduces manual inspection, and provides an automatic response to abnormal water conditions. It demonstrates the practical application of embedded systems in smart drainage management.

# CHAPTER 1 – INTRODUCTION

A drainage system is an important part of urban infrastructure that helps remove excess water from roads, buildings, and surrounding areas. However, conventional drainage systems may become blocked due to waste materials, plastic, mud, and other debris. Heavy rainfall can also increase the water level and cause overflow or waterlogging.

To overcome these problems, a Smart Water Drainage System using an STM32 microcontroller is proposed. The system continuously monitors water levels using waterproof ultrasonic sensors. Two sensors are placed at the upstream and downstream sections of the drainage channel to compare water levels.

The STM32 microcontroller processes the sensor readings and identifies abnormal conditions. When the water level increases, the system can activate a pump or open a gate to control the water flow. A buzzer and LCD display provide warning information, while an optional Wi-Fi module can send alerts remotely.

This system provides an efficient approach to drainage monitoring and helps prevent overflow through early detection and automatic control.

## Objectives

The main objectives of the Smart Water Drainage System are:

- To continuously monitor the water level in drainage channels.
- To detect possible blockages by comparing upstream and downstream water levels.
- To automatically control a water pump or drainage gate.
- To generate warning alerts during abnormal water conditions.
- To reduce manual inspection and improve drainage management.
- To develop a smart and cost-effective drainage monitoring prototype.

# CHAPTER 2 – LITERATURE SURVEY

Traditional drainage systems mainly depend on manual inspection to identify blockages and water overflow. These methods may not provide immediate information about drainage conditions.

Modern drainage monitoring systems use sensors and microcontrollers to monitor water levels automatically. Ultrasonic sensors are commonly used to measure water distance without direct contact with water. Microcontrollers process these readings and control external devices based on predefined conditions.

Embedded controllers such as STM32 provide better processing capabilities and multiple input/output interfaces for sensor-based applications. By comparing water levels at different points, the system can identify possible drainage obstructions.

The integration of sensors, automatic pump control, warning systems, and wireless communication provides an effective method for improving drainage monitoring. The proposed project combines these technologies to develop a smart water drainage prototype.

# CHAPTER 3 – PROPOSED METHODOLOGY

The proposed Smart Water Drainage System uses an STM32F103C8T6 microcontroller as the main processing unit.

The system consists of the following components:

- STM32F103C8T6 microcontroller (Blue Pill).
- Two waterproof ultrasonic sensors.
- Float switch.
- Rain sensor (optional).
- DC water pump.
- Servo motor.
- Motor driver.
- LCD display.
- Buzzer.
- ESP8266 Wi-Fi module (optional).
- Power supply.
- Connecting wires.

The ultrasonic sensors continuously measure the water levels at two different locations. The STM32 controller compares the sensor readings and identifies possible blockages. Depending on the water level, the controller activates the pump or operates the drainage gate.

# CHAPTER 4 – HARDWARE DESCRIPTION

## STM32F103C8T6 MICROCONTROLLER

The STM32F103C8T6, commonly known as the Blue Pill board, is the main controller used in this project. It is based on the ARM Cortex-M3 processor and is suitable for embedded system applications.

### Features:

- ARM Cortex-M3 processor.
- 32-bit microcontroller.
- Operating frequency up to 72 MHz.
- Multiple GPIO pins.
- ADC and timer peripherals.
- UART, SPI, and I2C communication interfaces.
- Low-power embedded operation.

The STM32 receives information from the sensors, processes the readings, and controls the pump, servo motor, buzzer, and display.

## ULTRASONIC SENSOR

The waterproof ultrasonic sensors are used to measure the water level without direct contact with water.

Two sensors are used in the system:

- Upstream sensor measures the water level before the debris filter.
- Downstream sensor measures the water level after the debris filter.

The STM32 compares both readings to identify a possible obstruction in the drainage channel.

## FLOAT SWITCH

The float switch is used as an additional water-level detection device. It provides a backup signal when the water reaches a predefined high-level position.

It helps improve the reliability of the drainage monitoring system.

## RAIN SENSOR

The rain sensor is an optional component used to detect rainfall conditions. It provides additional information about possible increases in drainage water levels.

## DC WATER PUMP

The DC water pump is used to remove excess water from the drainage channel. It is controlled by the STM32 through a suitable motor driver.

When the water level reaches a high condition, the controller can activate the pump if the outlet is safe.

## SERVO MOTOR

The servo motor is used to operate the drainage gate. Based on the water-level condition, the STM32 sends a control signal to adjust the gate position.

## LCD DISPLAY

The LCD display is used to show the water-level condition and system status. It helps users monitor the drainage system locally.

## BUZZER

The buzzer produces an audible warning when the system detects a critical water level or possible blockage.

## ESP8266 WI-FI MODULE

The ESP8266 is an optional wireless communication module. It can be used to transmit water-level information and warning alerts to a remote monitoring system.

## POWER SUPPLY

A suitable low-voltage DC power supply is used to operate the microcontroller and other electronic components. Proper motor driver and electrical protection circuits are required for safe pump operation.

# CHAPTER 5 – SOFTWARE IMPLEMENTATION

The system can be programmed using STM32CubeIDE and STM32CubeMX with Embedded C and HAL drivers.

The software continuously reads the values from the ultrasonic sensors and processes the information using the STM32 microcontroller.

### The program performs the following steps:

1. Initialize the STM32 microcontroller.
2. Configure the ultrasonic sensors and input/output pins.
3. Read the upstream and downstream water levels.
4. Calculate and compare the water-level readings.
5. Identify possible drainage blockages.
6. Check the water-level condition.
7. Activate the pump or operate the servo gate when required.
8. Display the system status on the LCD.
9. Activate the buzzer during critical conditions.
10. Send optional remote alerts using the ESP8266 Wi-Fi module.

The system uses predefined water-level thresholds to determine the required action. These thresholds can be adjusted based on sensor calibration and prototype testing.

# CHAPTER 6 – WORKING PRINCIPLE

The Smart Water Drainage System works based on ultrasonic sensing, water-level comparison, and automatic control.

Two waterproof ultrasonic sensors are installed at the upstream and downstream sections of the drainage channel. These sensors continuously measure the distance between the sensor and the water surface.

The sensor readings are sent to the STM32F103C8T6 microcontroller. The controller processes the readings and determines the water-level condition.

When the water level is normal, the system continues monitoring without activating the pump.

When the water level increases, the controller can open the drainage gate or activate the pump if the outlet is safe.

If the upstream water level remains significantly higher than the downstream water level, the system identifies a possible blockage and generates an alert.

### Water-Level Conditions

- **0–40% – NORMAL:** Continuous water-level monitoring.
- **40–70% – ELEVATED:** Open the drainage gate if the outlet is safe.
- **70–90% – HIGH:** Activate the water pump if the outlet is safe.
- **90% and above – CRITICAL:** Generate an emergency warning and initiate safe drainage control.

The buzzer and LCD display provide warning information during abnormal conditions. An optional ESP8266 module can transmit the information for remote monitoring.

# CHAPTER 7 – APPLICATIONS

The Smart Water Drainage System can be used in various applications such as:

- Urban drainage systems.
- Roadside drainage channels.
- Residential areas.
- Industrial drainage systems.
- Smart city infrastructure.
- Rainwater management systems.
- Flood monitoring systems.
- Underground drainage networks.

The system can also be used in educational projects to demonstrate sensor-based monitoring and automatic control using embedded microcontrollers.

# CHAPTER 8 – RESULTS AND DISCUSSION

The proposed Smart Water Drainage System is designed to monitor water levels and identify possible drainage blockages using two waterproof ultrasonic sensors.

The STM32 microcontroller processes the sensor readings and compares the upstream and downstream water levels. When a significant difference is detected, the system identifies a possible obstruction and generates an alert.

When the water level increases, the controller can activate the water pump or operate the drainage gate according to the predefined control conditions.

The LCD display provides local status information, and the buzzer generates warning signals during critical conditions. The optional ESP8266 module provides the possibility of remote monitoring.

The prototype demonstration can be performed using a transparent drainage channel. Normal water flow and blocked-flow conditions can be simulated by adding debris near the filter section.

The proposed system demonstrates the integration of ultrasonic sensors, STM32 microcontroller, automatic control devices, and warning systems for intelligent drainage monitoring.

# CHAPTER 9 – CONCLUSION AND FUTURE SCOPE

## Conclusion

The Smart Water Drainage System using the STM32F103C8T6 microcontroller provides an intelligent approach to monitoring drainage conditions and detecting possible blockages.

The system uses two waterproof ultrasonic sensors to measure upstream and downstream water levels. The STM32 controller processes the sensor information and controls the pump or drainage gate based on predefined conditions.

The project helps in understanding the practical applications of embedded systems, ultrasonic sensors, microcontroller programming, motor control, and wireless communication.

The proposed system can help reduce manual inspection, provide early warnings, and improve drainage management.

## Future Scope

The system can be further improved by adding advanced features such as:



- IoT-based remote monitoring through a mobile application.
- GPS-based drainage location tracking.
- Cloud-based water-level data storage.
- Solar-powered drainage monitoring units.
- Rainfall prediction and early flood warnings.
- Automatic debris removal mechanisms.
- Multiple sensor networks for large drainage systems.

These improvements can make the system more intelligent, reliable, and suitable for smart city applications.

# OUTPUT

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/f3f5d0e1-df4e-424c-bacf-9187ee9da677" />
The expected output of the Smart Water Drainage System is the continuous monitoring of water levels using two ultrasonic sensors.

When normal water flow is detected, the system remains in monitoring mode. When a possible blockage is identified due to a significant difference between upstream and downstream water levels, the buzzer generates an alert.

When the water level becomes high, the STM32 controller activates the pump or operates the drainage gate under safe conditions.

The LCD displays the current water-level condition and system status. Optional Wi-Fi communication can also be used to send information to a remote monitoring system.

Thus, the proposed system provides an intelligent method for drainage monitoring, blockage detection, and automatic water management.
