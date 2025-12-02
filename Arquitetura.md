# Componentes

- Sensor Ultrassônico HC-SR04, pois é o de melhor custo benefício
- ESP32 DevKit V1, pois já vem com suporte nativo a Wi-Fi
- Usaremos um sensor por lixeira conectados ao ESP32 por meio de jumpers

# Rede

## Protocolo Wi-Fi
Escolhemos ele ao invés do LoRaWan, pois o ESP32 já vem com ele embutido, e não iriamos nos beneficiar de um módulo LoRaWAN numa smart city.

## Protocolo HTTP

Escolhemos este protocolo (ao invés do MQTT), pois são informações que serão consumidas por outros sistemas, como nossa página Web, e não com outros componentes IoT

# Processamento e Aplicação

Usaremos o Firebase como plataforma de nuvem, onde será hospedado nosso banco de dados (Realtime Database), escolhemos ele por conta de suas features pré-prontas, como autenticação e um banco de dados em realtime, muito útil para projetos IoT. O ESP32 fará conexão direta com o firebase, enviando as informações para ele via HTTP. Estas informações serão consumidas por uma aplicação react hospedada na AWS.

