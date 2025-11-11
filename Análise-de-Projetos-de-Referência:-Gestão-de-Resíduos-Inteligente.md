## Projeto 1: Monitoramento B2C (Business-to-Consumer) com App

**Nome e/ou fonte do projeto:**  
Smart Garbage Monitoring System (Instructables) 

**Descrição resumida:**  
Este projeto foca em uma solução voltada ao usuário final (B2C), cujo objetivo é o monitoramento pessoal conveniente.  
O sistema utiliza um sensor ultrassônico montado na tampa da lixeira para medir o nível de lixo em tempo real.  
Os dados de porcentagem de preenchimento são processados por um microcontrolador e enviados via Wi-Fi para a plataforma Blynk.  
O usuário pode acompanhar remotamente o status por meio de um aplicativo móvel, que exibe indicadores visuais (LEDs virtuais) representando o nível de preenchimento.

**Lixeira real / Protótipo físico / Simulação:**  
Protótipo físico. O guia detalha a montagem dentro de um recipiente plástico real, incluindo vedação à prova d’água. 

**Sensores e microcontroladores utilizados:**
- **Sensor:** 1x Sensor Ultrassônico (para medir a distância/nível).   
- **Microcontrolador:** 1x Arduino MKR1000 (com Wi-Fi integrado). 

**Conectividade e protocolo:**
- **Conectividade:** Wi-Fi (biblioteca `WiFi101`).   
- **Protocolo:** Nuvem Blynk (para comunicação entre MCU e servidores). 

**Visualização dos dados:**  
Aplicativo móvel Blynk. A interface exibe LEDs virtuais indicando o nível:  
- Verde (0–25%)  
- Laranja (25–65%)  
- Vermelho (65–100%) 

**Principais diferenciais ou limitações:**
- **Diferencial:** Lógica de alerta dupla (nível > 75% **ou** lixo parado por mais de 2 dias).  
- **Limitação:** Alimentação por pilhas AA, sem *deep sleep*, o que reduz a autonomia. 

**Link de referência:**  
[Smart Garbage Monitoring System - Instructables](https://www.instructables.com/Smart-Garbage-Monitoring-System-Using-Internet-of-/) 

---

## Projeto 2: Logística de Frota B2B (Business-to-Business)

**Nome e/ou fonte do projeto:**  
IoT Project Garbage Monitoring System for Smart Cities (Hackster.io) 

**Descrição resumida:**  
Este projeto é uma prova de conceito para uma solução B2B, voltada a cidades inteligentes e gestão de frotas.  
O foco é otimizar a coleta de resíduos, reduzindo custos e consumo de combustível.  
Os dados dos sensores são enviados à plataforma ThingsIO.AI, permitindo o planejamento de rotas de coleta em tempo real com base no nível de preenchimento das lixeiras. 

**Lixeira real / Protótipo físico / Simulação:**  
Protótipo físico de bancada (NodeMCU, HC-SR04, Breadboard). 

**Sensores e microcontroladores utilizados:**
- **Sensor:** 1x Sensor Ultrassônico HC-SR04.   
- **Microcontrolador:** 1x NodeMCU ESP8266. 

**Conectividade e protocolo:**
- **Conectividade:** Wi-Fi (nativo do ESP8266).   
- **Protocolo:** Plataforma [ThingsIO.AI](https://www.facebook.com/thingsioai/) (HTTP ou MQTT). 

**Visualização dos dados:**  
Dashboard empresarial da ThingsIO.AI, com análise de dados e gestão de dispositivos. 

**Principais diferenciais ou limitações:**
- **Diferencial:** Foco em otimização de rotas e economia de combustível.  
- **Diferencial lógico:** Mesma lógica de gatilho duplo (nível > 75% ou tempo > 2 dias).  
- **Limitação:** Protótipo de bancada simples; o valor está na integração com o backend. 

**Link de referência:**  
[IoT Project Garbage Monitoring System for Smart Cities - Hackster.io](https://www.hackster.io/pankaj6/iot-project-garbage-monitoring-system-for-smart-cities-f549b6) 

---

## Projeto 3: Unidade de Campo Autônoma (com GPS e Alerta GSM)

**Nome e/ou fonte do projeto:**  
Smart Dustbin with ESP8266 and GPS (JustDoElectronics) 

**Descrição resumida:**  
Este projeto tem como foco a **resiliência e rastreabilidade de ativos**, sendo ideal para lixeiras instaladas em locais sem Wi-Fi ou que necessitam de mobilidade (como canteiros de obras e áreas rurais).  
O sistema utiliza um **ESP8266** com um **sensor ultrassônico** para medir o nível de lixo, integrando múltiplos módulos: um **GSM (SIM800L)** para envio de alertas via SMS, e um **GPS (NEO-6M)** para adicionar a localização nos avisos.  
Além disso, pode se conectar à internet via **Wi-Fi** e integrar-se à plataforma **IFTTT**, permitindo automações em nuvem (como envio de e-mails ou notificações push). O status local é exibido em um **display LCD 16x2**.

**Lixeira real / Protótipo físico / Simulação:**  
Protótipo físico de bancada.  
A lista de componentes (ESP8266, GSM, GPS, LCD, Zero PCB) indica um protótipo funcional e tecnicamente complexo, projetado para validar a integração entre as diferentes tecnologias de comunicação. 

**Sensores e microcontroladores utilizados:**
- **Sensor de volume:** 1x Sensor Ultrassônico  
- **Módulos de conectividade/localização:** 1x GSM SIM800L, 1x GPS NEO-6M  
- **Microcontrolador:** 1x ESP8266 (NodeMCU)  
- **Display local:** 1x LCD 16x2 com interface I2C

**Conectividade e protocolo:**
- **Conectividade:** Híbrida (Wi-Fi + Celular)  
  - Wi-Fi: biblioteca `ESP8266WiFi.h`  
  - GSM/GPS: comunicação via `SoftwareSerial.h`  
- **Protocolos utilizados:**  
  - **HTTP:** para acionar eventos via `maker.ifttt.com`  
  - **AT Commands:** para envio de SMS através do módulo GSM

**Visualização dos dados:**
- **Alerta remoto (Internet):** Plataforma IFTTT (automação de notificações e e-mails)  
- **Alerta remoto (Celular):** Envio de SMS com o status da lixeira (exemplo: `"Dustbin1 is full"`)  
- **Visualização local:** Display LCD 16x2 mostrando o nível de preenchimento em tempo real

**Principais diferenciais ou limitações:**
- **Diferencial (Resiliência):** Conectividade redundante — o sistema pode operar tanto via Wi-Fi quanto via GSM, garantindo comunicação mesmo em áreas sem cobertura de internet.  
- **Diferencial (Mobilidade):** O módulo GPS adiciona rastreabilidade, permitindo que o alerta inclua um link direto do Google Maps com a localização exata da lixeira.  
- **Limitação:** Alta complexidade de hardware e integração. Requer gerenciamento energético mais avançado devido ao uso simultâneo de Wi-Fi, GSM e GPS.

**Link de referência:**  
[Smart Dustbin with ESP8266 and GPS – JustDoElectronics](https://justdoelectronics.com/smart-dustbin-with-esp8266-and-gps/) 


---

## Referências

 Instructables – Smart Garbage Monitoring System.  
 Hackster.io – IoT Project Garbage Monitoring System for Smart Cities.  
 justdoelectronics – Smart Dustbin with ESP8266 and GPS
