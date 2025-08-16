# Arduino UNO Clap Switch

An Arduino-based **sound-activated control system** that switches electrical appliances on/off with a clap.  
This project demonstrates how simple sound detection can be used for **home automation, assistive technology, and IoT applications**.

---

## 🔹 Features
- Detects clap sound using a **microphone sensor**.  
- Controls appliances via **relay module**.  
- Implements **debouncing logic** for accurate detection.  
- Works with both **AC and DC loads** (bulbs, fans, etc.).  
- Simulated and tested using **Tinkercad** before hardware deployment.  

---

## 🔹 Components Used
- Arduino UNO  
- Microphone Sound Sensor Module (Clap Sensor)  
- Relay Module (5V)  
- Jumper Wires  
- 5V/AC Bulb  
- External Power Supply  

---

## 🔹 Circuit Architecture
1. **Input Layer**: Microphone sensor detects claps.  
2. **Processing Layer**: Arduino UNO processes signals.  
3. **Output Layer**: Relay switches devices on/off.  
4. **Power Layer**: 5V for Arduino, external power for appliances.  


🔹 Circuit Diagram 
	•	Arduino UNO → connected to Microphone Sound Sensor on pin 8.
	•	Relay Module connected to pin 7 of Arduino.
	•	Bulb/Appliance connected to relay output.
	•	Power Supply (5V for Arduino, external AC/DC for bulb).


---

🔹 Applications
	•	Home Automation – Control lights, fans, and appliances.
	•	Assistive Technology – Helps people with mobility impairments.
	•	Entertainment Systems – Control TVs, speakers, projectors.
	•	Robotics – Use clap detection as a robot trigger.
	•	Smart Lighting – Clap-based on/off and brightness control.


🔹 Future Scope
	•	Multi-device control with different clap patterns.
	•	Integration with Alexa/Google Assistant.
	•	Machine learning for advanced sound recognition.
	•	Mobile app to configure sensitivity and device mapping.

⸻
