## EXP 4:  Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.• Few-shot Prompting - Chain of Thought - Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

## Name: Sowmiya R
## Reg No: 212225040420

## AIM:

To generate prompts using Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting, compare the outputs using different AI tools, and evaluate them using the Rubric Method.

## EXPLANATION:

Prompt Engineering is the process of designing effective instructions to get accurate and relevant responses from AI tools. Different prompting techniques help improve the quality of AI-generated outputs.

## Scenario and Use Case
## Scenario: Smart Irrigation System

Traditional irrigation methods often waste water because farmers do not know the exact water requirements of crops. A Smart Irrigation System uses IoT sensors to monitor soil moisture and automatically supply water when needed.

<img width="600" height="450" alt="image" src="https://github.com/user-attachments/assets/70a2c651-29d1-464e-b2a3-e1a531e5a284" />

## Target Audience:
Farmers, agricultural departments, and agricultural engineers.

## Main Objectives:

- Reduce water wastage.
- Monitor soil moisture levels.
- Automatically control water pumps.
- Improve crop growth.
- Reduce manual work in agriculture.

# Prompt Engineering Techniques
## 1. Zero-shot Prompting

**Definition:** Giving an instruction to AI without providing any examples.

**Prompt:**

Explain how a Smart Irrigation System uses IoT sensors to monitor soil moisture and reduce water wastage. Give a simple real-world example.

### Chatgpt:
#### Smart Irrigation System Using IoT
A Smart Irrigation System uses IoT sensors to monitor soil moisture and automatically control water supply.

#### Working:
1. Soil moisture sensors check the water level in the soil.
2. The sensor sends data to a microcontroller.
3. If the soil is dry, the water pump turns ON.
4. If the soil has enough moisture, the pump turns OFF.

#### Real-World Example:
In a smart farm, sensors detect dry soil and automatically turn ON the water pump. Once the soil gets enough water, the pump turns OFF.

### Copilot:

A Smart Irrigation System uses IoT soil moisture sensors to monitor how much water is in the soil. When the soil becomes dry, the system automatically turns on the sprinkler or pump. Once enough moisture is reached, it turns the water off, reducing water wastage.
**Example:** In a tomato farm, sensors detect dry soil and start drip irrigation automatically. When the soil becomes moist, the system stops watering, saving water and improving crop growth.


## 2. Few-shot Prompting

**Definition:** Providing a few examples before asking AI to perform a similar task.

**Prompt:**

"Consider these examples:

- Soil moisture 20% – Turn ON the water pump.
- Soil moisture 80% – Turn OFF the water pump.
- Soil moisture 45% – Continue monitoring.

Now, soil moisture is 15%. What action should the system take?"

### Chatgpt:
Since the soil moisture is **15% (below 20%)**, the system should **turn ON the water pump** to provide water to the plants.

### Copilot:
The system should turn ON the water pump because the soil moisture is 15%, which is below the low-moisture threshold (similar to 20% in the example).
Answer: Turn ON the water pump. ✅

## 3. Chain of Thought Prompting
**Definition:** Asking AI to solve a problem through step-by-step analysis.

**Prompt:**

"A farmer has low soil moisture and limited water supply. Explain step by step how a Smart Irrigation System can manage water and help crops grow."

### Chatgpt:
### **Smart Irrigation System**

1. **Monitoring:** Soil moisture sensors check the water level in the soil.
2. **Data Collection:** Sensors send the readings to a microcontroller.
3. **Decision:** The system identifies whether the soil needs water.
4. **Water Supply:** The pump turns ON when the soil is dry.
5. **Water Saving:** The pump turns OFF when sufficient moisture is reached.
6. **Crop Growth:** Plants receive the required water, helping them grow healthily.

**Real-World Example:** A farmer uses IoT sensors to water crops only when needed, saving limited water and reducing wastage.
<img width="811" height="460" alt="image" src="https://github.com/user-attachments/assets/a5b8ee4e-0546-4bde-9929-2001e5adc48f" />

### Copilot:
Step 1: Soil moisture sensors detect that the soil is dry.
Step 2: The sensors send the moisture data to the Smart Irrigation System.
Step 3: The system checks the available water supply and decides how much water is needed.
Step 4: The irrigation system turns on the pump or drip irrigation to provide water only where needed.
Step 5: Sensors continue monitoring the soil while watering.
Step 6: When the soil reaches the required moisture level, the system automatically turns off the water.

          Start
            │
            ▼
  Check Soil Moisture
            │
            ▼
     Is Soil Dry?
        /      \
      Yes       No
       │         │
       ▼         ▼
 Turn ON      Continue
 Irrigation  Monitoring
       │
       ▼
 Provide Water to Crops
       │
       ▼
 Monitor Moisture Level
       │
       ▼
 Is Required Moisture Reached?
        /      \
      No        Yes
      │          │
      ▼          ▼
 Continue     Turn OFF
 Watering    Irrigation
                 │
                 ▼
          Healthy Crops
                 │
                 ▼
                End

## 4. Persona Pattern
**Definition:** Assigning a specific role to AI to generate responses from that perspective.

**Prompt:**

"Act as an agricultural expert. Suggest suitable sensors and technologies for developing a Smart Irrigation System. Explain how they help farmers save water."

### Chatgpt:
#### **Smart Irrigation System – Sensors and Technologies**
As an agricultural expert, I suggest the following sensors and technologies:

1. **Soil Moisture Sensor:** Measures soil water level and helps avoid unnecessary watering.
2. **Temperature Sensor:** Measures temperature to understand water requirements.
3. **Rain Sensor:** Detects rainfall and stops irrigation when rain is sufficient.
4. **IoT Technology:** Sends sensor data to a mobile app for monitoring.
5. **Automatic Water Pump:** Turns ON/OFF based on soil moisture readings.

**Real-World Example:** A farmer uses these sensors to monitor soil conditions. When the soil becomes dry, the pump automatically supplies water.

### Copilot:
Suitable Sensors & Technologies:

- Soil Moisture Sensor – Measures soil water level.
- Rain Sensor – Detects rainfall.
- Temperature & Humidity Sensor – Monitors weather conditions.
- IoT Controller (ESP32/Arduino) – Automates irrigation.
How They Save Water: The system waters crops only when needed, stops irrigation during rain, and prevents overwatering. This reduces water wastage and helps crops grow healthy. 🌱💧

## 5. Reverse Prompting
**Definition:** Asking AI to generate an effective prompt for a particular task.

**Prompt:**

"I want to create a project report on Smart Irrigation using IoT. Generate a suitable prompt that includes its objectives, components, working process, advantages, and applications."

### Chatgpt:
### **Prompt for Smart Irrigation System Using IoT**

Act as an IoT project expert. Generate a simple project report on **Smart Irrigation System Using IoT**.

Include the following sections:

1. Introduction
2. Objectives of the project
3. Components required (sensors, microcontroller, water pump, etc.)
4. Working process
5. Advantages
6. Real-world applications
7. Conclusion

Use simple English and explain each section briefly with suitable real-world examples.

Add project implementation detailsInclude report formatting requirements

### Copilot:
**Project Report Prompt: Smart Irrigation System Using IoT**

Prepare a detailed project report on **Smart Irrigation System Using IoT**. Include the following sections:

1. **Introduction** – Explain the concept of IoT and its role in smart agriculture.
2. **Objectives** – Describe the main goals of the system, such as reducing water wastage, automating irrigation, and improving crop growth.
3. **Components Required** – Explain the hardware and software components, including soil moisture sensor, temperature and humidity sensor, water pump, Arduino/ESP32 controller, Wi-Fi module, and mobile application.
4. **Working Process** – Describe step-by-step how sensors collect data, send it to the controller, and automatically control irrigation based on soil conditions.
5. **Advantages** – Discuss benefits such as water conservation, reduced labor, improved crop yield, and efficient resource management.
6. **Applications** – Explain the use of smart irrigation in farms, gardens, greenhouses, and landscaping.
7. **Conclusion** – Summarize how IoT-based irrigation supports sustainable and efficient agriculture.

Include a simple flowchart and a real-world example to illustrate the system's operation.

## 6. Graph Prompting
**Definition:** Asking AI to represent information using graphs, flowcharts, or diagrams.

**Prompt:**

"Create a flowchart for a Smart Irrigation System showing how soil moisture is checked and the water pump is automatically turned ON or OFF."

### Chatgpt:
### **Flowchart – Smart Irrigation System Using IoT**

<img width="648" height="522" alt="image" src="https://github.com/user-attachments/assets/488358f1-027b-47c4-8ad7-b4416f6f3775" />

**Explanation:**

1. Start the system.
2. Sensor checks soil moisture.
3. If soil is dry, the pump turns ON.
4. Otherwise, the pump remains OFF.
5. The system continuously monitors soil moisture.

### Copilot: 
           ┌─────────┐
           │  Start  │
           └────┬────┘
                │
                ▼
      ┌───────────────────┐
      │ Check Soil        │
      │ Moisture Level    │
      └───────┬───────────┘
              │
              ▼
      ┌───────────────────┐
      │ Is Soil Moisture  │
      │ Below Threshold?  │
      └───────┬─────┬─────┘
              │Yes  │No
              ▼     ▼
    ┌────────────┐ ┌────────────┐
    │ Turn ON    │ │ Turn OFF   │
    │ Water Pump │ │ Water Pump │
    └─────┬──────┘ └─────┬──────┘
          │              │
          ▼              ▼
 ┌─────────────────┐ ┌─────────────────┐
 │ Continue        │ │ Continue        │
 │ Irrigation      │ │ Monitoring      │
 └──────┬──────────┘ └──────┬──────────┘
        │                   │
        └─────────┬─────────┘
                  │
                  ▼
       ┌─────────────────┐
       │ Check Soil      │
       │ Moisture Again  │
       └──────┬──────────┘
              │
              ▼
           ┌─────┐
           │ End │
           └─────┘

## 7. Active Prompting

**Definition:** Allowing AI to ask questions to collect missing information before generating a suitable response.

**Prompt:**

"I want to develop a Smart Irrigation System. Ask me questions about farm size, crop type, soil type, and water availability before suggesting a suitable system."

### Chatgpt:
Before suggesting a suitable Smart Irrigation System, I need a few details about your farm.

1\. **Farm Size:** How large is your farm? (Small, Medium or Large)
2\. **Crop Type:** What crops do you grow? (Rice, wheat, vegetables, fruits, etc.)
3\. **Soil Type:** What type of soil do you have? (Sandy, clay, loamy, etc.)
4\. **Water Availability:** How much water is available? (Limited, Moderate or Sufficient)
Based on your answers, I can suggest suitable IoT sensors, technologies and an irrigation method.

### Copilot: 
To design the most suitable Smart Irrigation System, please answer these questions:

- Farm Size: What is the size of your farm (in acres or hectares)?
- Crop Type: What crops are you growing (e.g., rice, wheat, tomatoes, vegetables)?
- Soil Type: What type of soil do you have (sandy, clay, loamy, or mixed)?
- Water Availability: What is your water source (well, river, tank, rainwater) and is the water supply limited or sufficient?
- Power Source: Do you have access to electricity, solar power, or both?
- Budget: Are you looking for a low-cost, medium-cost, or advanced smart irrigation system?
- Remote Monitoring: Would you like to monitor and control irrigation using a mobile phone app?

Based on your answers, I can recommend the most suitable sensors, controller (Arduino/ESP32), irrigation method (drip or sprinkler), and IoT features for your farm. 🌱💧

## Result Analysis

- Zero-shot Prompting provides direct answers without examples.
- Few-shot Prompting improves responses using examples.
- Chain of Thought helps solve problems step by step.
- Persona Pattern generates role-based responses.
- Reverse Prompting helps create effective prompts.
- Graph Prompting represents information visually.
- Active Prompting collects missing information before generating a solution.
  
## Comparison of AI Tools

| Prompt Technique  | ChatGPT                                                                               | Microsoft Copilot                                                                      |
| ----------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Zero-shot         | ChatGPT provided a clear and detailed explanation of the Smart Irrigation system.     | Copilot provided a concise explanation with relevant examples.                         |
| Few-shot          | ChatGPT followed the given examples and identified the correct pump action.           | Copilot applied the examples correctly and gave a direct answer.                       |
| Chain of Thought  | ChatGPT explained the water management process in a logical sequence.                 | Copilot provided practical steps with a focus on saving water.                         |
| Persona           | ChatGPT suggested suitable sensors and explained their functions clearly.             | Copilot gave practical sensor recommendations with real-world applications.            |
| Reverse Prompting | ChatGPT generated a well-structured prompt covering all the required report sections. | Copilot generated a short and organized prompt with the main requirements.             |
| Graph Prompting   | ChatGPT presented the irrigation process in a clear flowchart structure.              | Copilot provided a simple flow with understandable decision steps.                     |
| Active Prompting  | ChatGPT asked relevant questions to understand the project requirements.              | Copilot asked practical questions to collect information before suggesting a solution. |

## Overall Evaluation

| Evaluation Criteria | ChatGPT                                                          | Microsoft Copilot                                         |
| ------------------- | ---------------------------------------------------------------- | --------------------------------------------------------- |
| Reasoning           | Provided detailed explanations and logical step-by-step answers. | Provided practical reasoning and concise solutions.       |
| Correctness         | Gave technically relevant information and suitable suggestions.  | Gave relevant information with practical recommendations. |
| Token Usage         | Used more tokens when providing detailed explanations.           | Generally used fewer tokens with shorter responses.       |


## RESULT:

Thus, the seven prompt engineering techniques were successfully designed and applied to the Smart Irrigation System use case. The generated responses were compared using ChatGPT and Microsoft copilot and evaluated using the Rubric Method. The experiment demonstrated how different prompting techniques improve the quality and effectiveness of AI-generated responses.
