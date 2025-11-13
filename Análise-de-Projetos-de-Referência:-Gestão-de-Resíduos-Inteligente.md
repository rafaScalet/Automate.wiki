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

## Projeto 4: Monitoramento de Nível de Lixeiras Usando LoRaWAN

**Nome e/ou fonte do projeto:**  
Sistema de Monitoramento de Nível de Lixeiras Aplicado a Cidades Inteligentes (EESC/USP)

**Descrição resumida:**  
Este projeto teve como objetivo criar lixeiras inteligentes capazes de medir o nível de resíduos e enviar os dados para uma aplicação. O sistema priorizou **baixo consumo de energia**, **atualização a cada 10 minutos** e **ampla cobertura**. Foi utilizado um protótipo em papelão com a **placa Heltec WiFi LoRa 32 (V2)** e o **sensor ultrassônico HC-SR04**, comunicando-se via **protocolo LoRaWAN**. A rede foi composta por nós (lixeiras), gateways (antenas feitas com a mesma placa) e um servidor na **plataforma The Things Network**, que enviava os dados à aplicação **TagoIO**. Os testes foram bem-sucedidos, mas apresentaram desafios no consumo de energia e na perda de pacotes devido ao uso de componentes de baixo custo.

**Lixeira real / Protótipo físico / Simulação:**  
Protótipo físico, feito de caixas de papelão.

**Sensores e microcontroladores utilizados:**
- **Sensor de Volume:** 1x Sensor Ultrassônico HC-SR04.
- **Modulo de Conectividade:** 1x Heltec WiFi LoRa 32 (V2).

**Conectividade e protocolo:**
- **Conectividade:** LoRa (incluso no Heltec WiFi LoRa 32 (V2)).
- **Protocolo:** Protocolo LoRaWAN.

**Visualização dos dados:**  
Um Servido na Internet para o processamento de dados, e uma plataforma para visualização:
- **Servidor na Interner:** Plataforma The Things Network.
- **Aplicação de Visualização:** Plataforma Tago IO.

**Principais diferenciais ou limitações:**
- **Diferencial (Arquitetura):** Utiliza o protocolo LoRaWAN e sua arquitetura, onde, além das lixeiras (nós), são necessários antenas (Gateways) que vão se comunicar com os dispositivos e enviar os sinais para o Servidor na Internet. Isso faz com que o projeto vise uma alta área de cobertura.
- **Limitação (Energia):** O consumo de energia do primeiro protótipo desse projeto teve um consumo de energia mais alto que o esperado, necessitando da criação de um 2º protótipo.
- **Limitação (Sinal):** Devido ao baixo custo das peças, haviam constantes perdas de sinais, já que as peças não eram adequadas para uma alta área de corbertura.

**Link de referência:**  
[Sistema de Monitoramento de Nível de Lixeiras Aplicado a Cidades Inteligentes - EESC/USP](https://bdta.abcd.usp.br/directbitstream/68494a95-b979-4032-9aea-10d202d4cb78/Almeida_HenriqueToledo_tcc.pdf)

---

## Projeto 5: SOLIDBITS — Monitoramento da Produção e Gestão da Coleta de Resíduos Sólidos

**Nome e/ou fonte do projeto:**  
SOLIDBITS: Design de Sistemas para Monitoramento da Produção e Gestão da Coleta de Resíduos Sólidos (UFC/Campus Quixadá)

**Descrição resumida:**  
O projeto SOLIDBITS desenvolveu **lixeiras inteligentes** capazes de analisar o **nível de preenchimento e o peso dos resíduos**, enviando os dados para uma aplicação de monitoramento. As leituras são realizadas **a cada minuto** ou **sempre que a tampa da lixeira é fechada**.
O sistema utiliza **sensores ultrassônicos, de carga e de temperatura/umidade**, controlados por um **Arduino Uno** e conectados à internet por meio de um **módulo ESP8266**. Os dados são transmitidos via **protocolo MQTT** e visualizados em **dashboards interativas** desenvolvidas em Angular.

**Lixeira real / Protótipo físico / Simulação:**  
Protótipo físico com montagem completa de sensores e comunicação IoT.

**Sensores e microcontroladores utilizados:**
- **Microcontrolador:** 1x Arduino Uno.
- **Sensor de Volume:** 1x Sensor Ultrassônico HC-SR04.
- **Sensores de Peso:** 2x Sensores de carga (50 kg) com módulo HX711.
- **Sensor de Temperatura e Umidade:** 1x DHT22.
- **Sensor de Abertura/Fechamento:** 1x Sensor de efeito Hall U18524.
- **Módulo de Conectividade:** 1x ESP8266 + regulador LM1117.

**Conectividade e protocolo:**
- **Conectividade:** Wi-Fi (via módulo ESP8266).
- **Protocolo:** MQTT, utilizando a biblioteca `PubSubClient`.

**Visualização dos dados:**  
Aplicação web com dashboards e controle de monitoramento:
- **Frontend:** Framework Angular com bibliotecas **C3.js**, **D3.js** e **Flexbox Grid**.
- **Backend:** API desenvolvida em **Node.js**, com banco de dados **InfluxDB (InfluxData)**.

**Principais diferenciais ou limitações:**
- **Diferencial (Precisão dos Dados):** Utiliza múltiplos sensores — peso, nível e umidade/temperatura — para obter leituras mais precisas e confiáveis.
- **Diferencial (Integração Completa):** O projeto engloba toda a arquitetura IoT — sensores, microcontrolador, conectividade, backend e dashboards.
- **Limitação (Sensores):** Falhas nos sensores de tampa devido a folgas mecânicas e necessidade de calibragem do HX711.
- **Limitação (Leituras):** Temperatura e formato irregular dos resíduos afetaram as medições do nível de preenchimento.
- **Limitação (Conectividade):** Flutuações elétricas no ESP8266 causaram travamentos, exigindo reinicializações manuais.

**Link de referência:**  
[SOLIDBITS: Design de Sistemas para Monitoramento da Produção e Gestão da Coleta de Resíduos Sólidos - UFC/Campus Quixadá](https://repositorio.ufc.br/handle/riufc/39448)

---

## Referências

 Instructables – Smart Garbage Monitoring System.  
 Hackster.io – IoT Project Garbage Monitoring System for Smart Cities.  
 justdoelectronics – Smart Dustbin with ESP8266 and GPS.  
 EESC/USP – Sistema de Monitoramento de Nível de Lixeiras Aplicado a Cidades Inteligentes.  
 UFC/Campus Quixadá – SOLIDBITS: Design de Sistemas para Monitoramento da Produção e Gestão da Coleta de Resíduos Sólidos.
