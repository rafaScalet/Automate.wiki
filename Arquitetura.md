# Componentes

- Sensor Ultrassônico HC-SR04, pois é o de melhor custo benefício
- ESP32 DevKit V1, pois já vem com suporte nativo a Wi-Fi
- Usaremos um sensor por lixeira conectados ao ESP32 por meio de jumpers

# Rede

## Protocolo Wi-Fi
Escolhemos ele ao invés do LoRaWAN, pois o ESP32 já vem com ele embutido, e não iriamos nos beneficiar de um módulo LoRaWAN numa smart city.

## Protocolo HTTP e WebSocket

O protocolo HTTP será usado por nosso ESP32 para enviar as informações captadas pelos sensores diretamente para o nosso realtime database no Firebase, enquanto o WebSocket será utilizado por nosso frontend para receber as informações do Firebase, assim, mantendo a UI atualizada sem a necessidade de um botão "recarregar".

# Processamento e Aplicação

Usaremos o Firebase como plataforma de nuvem, onde será hospedado nosso banco de dados (Realtime Database), escolhemos ele por conta de suas features pré-prontas, como autenticação e um banco de dados em realtime, e por não ser necessário o uso do protocólo MQTT, muito útil para projetos IoT. O ESP32 fará conexão direta com o Firebase, enviando as informações para ele via HTTP. Estas informações serão consumidas por uma aplicação react hospedada na AWS.

# ESP32

Cada sensor (definido para teste) está ligado na seguinte porta:

- Lixeira0:
  - trig: 13
  - echo: 12
- Lixeira1:
  - trig: 14
  - echo: 27
- Lixeira2:
  - trig: 26
  - echo: 34