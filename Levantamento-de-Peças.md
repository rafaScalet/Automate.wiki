## Objetivo Geral
Desenvolver uma **lixeira inteligente de rua** equipada com sensores capazes de **monitorar o nível de lixo** e **enviar os dados para uma plataforma IoT**, otimizando **rotas de coleta urbana** e reduzindo custos operacionais.

A lixeira realiza medições periódicas do **nível de resíduos** por meio de um **sensor ultrassônico**.  
Os dados são processados pelo **microcontrolador STM32WL**, que transmite via **rede LoRaWAN** para um **gateway urbano**.  
Do gateway, as informações seguem para a **plataforma IoT** (dashboard web) que exibe indicadores de ocupação, envia alertas de coleta e armazena histórico para análise.

O projeto foi estruturado em duas fases:
- **Protótipo acadêmico:** validação do conceito com componentes acessíveis, fornecidos pela faculdade (ESP32 + Wi-Fi).  
- **Versão de produção:** implementação robusta, utilizando o **STM32WL** com comunicação **LoRaWAN**, alimentação via postes de iluminação e sensores de grau industrial.

## Arquitetura Geral
O sistema é dividido em quatro blocos principais:

1. **Aquisição de Dados:** sensor de nível ultrassônico.  
2. **Processamento:** microcontrolador STM32WL com LoRa integrado.  
3. **Comunicação:** rede LoRaWAN, gateway urbano e servidor LoRa.  
4. **Visualização:** dashboard web com status e alertas.

## Protótipo Acadêmico (Versão de Laboratório)
O objetivo dessa fase é **comprovar o funcionamento básico** da medição e comunicação entre o microcontrolador e o servidor.

| Componente | Função | Compatibilidade ESP32 | Justificativa Técnica | Link |
|-------------|---------|------------------------|------------------------|------|
| **ESP32 DevKit V1** | Microcontrolador principal com Wi-Fi integrado | Total | Simples de programar, com Wi-Fi e Bluetooth integrados; ideal para validação do conceito. | [ESP32 DevKit](https://www.espressif.com/en/products/devkits/esp32-devkitc/overview) |
| **Sensor Ultrassônico HC-SR04** | Mede distância do lixo até a tampa | Compatível via GPIO | Baixo custo e boa precisão para testes em bancada. | [HC-SR04 Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) |
| **Protoboard + Jumpers** | Conexões de teste | Universal | Facilita montagem sem solda. | [Protoboard 830 pontos](https://www.filipeflop.com/produto/protoboard-830-pontos/) |
| **Fonte 5V / 2A (ou USB-C)** | Alimentação do circuito | Compatível via VIN ou USB-C | Estável e segura para o ESP32, pode ser ligada no PC. | [Fonte 5V](https://www.baudaeletronica.com.br/fonte-5v-2a.html) |

## Versão de Produção
Na versão voltada à implantação urbana, o foco é **robustez, baixo consumo e comunicação de longo alcance**, mantendo a simplicidade do conceito inicial.

| Componente | Função | Justificativa Técnica | Compatibilidade STM32WL | Link |
|-------------|---------|------------------------|---------------------------|------|
| **STM32WL** | Microcontrolador principal com LoRa integrado | Ideal para aplicações IoT de baixo consumo e longo alcance. | Total | [STM32WL – STMicroelectronics](https://www.st.com/en/microcontrollers-microprocessors/stm32wl-series.html) |
| **Sensor Ultrassônico JSN-SR04T (V3)** | Mede o nível de lixo | Sonda selada (IP67), resistente à umidade e poeira. Excelente custo-benefício para ambientes externos. | Compatível via GPIO (Trigger/Echo) | [JSN-SR04T](https://www.eletrogate.com/sensor-ultrassonico-waterproof-jsn-sr04t-v3-0?srsltid=AfmBOopdRV2owb8rGVrOPPex1e9iyYCKyFDpg77MlgN7bkiAIpKZ3KRu) |
| **Fonte AC→DC 5V (ligação no poste)** | Alimentação contínua | Converte energia da iluminação pública em 5V DC; fornece energia estável ao sistema. | — | [Fonte 5V Industrial](https://www.baudaeletronica.com.br/fonte-chaveada-5v-3a.html) |
| **Carcaça IP67 metálica ou ABS industrial** | Proteção mecânica | Garante estanqueidade contra chuva e poeira; necessária para eletrônica exposta. | — | [Gabinete IP67](https://www.farnell.com/datasheets/1910734.pdf) |
| **Antena LoRa externa (SMA/u.FL)** | Comunicação | Amplia o alcance do sinal LoRa e reduz interferências. | — | [Antena LoRa](https://www.eletrogate.com/antena-lora-915mhz-sma) |

## Comparativo de Sensores para Produção
| Modelo | Tipo | Proteção | Alcance | Precisão | Custo (BRL) | Indicação |
|:--------|:------|:-----------|:----------|:------------|:--------------|:------------|
| **HC-SR04** | Ultrassônico comum | Nenhuma (interno) | 2 cm – 4 m | ±3 mm | R$ 15–25 | Protótipo acadêmico |
| **JSN-SR04T (V3)** | Ultrassônico selado | IP67 (sonda à prova d’água) | 20 cm – 4,5 m | ±2 mm | R$ 45–65 | **Padrão de produção urbana** |
| **TFmini-S LiDAR** | ToF óptico | IP65 (janela óptica selada) | 10 cm – 12 m | ±1 cm | R$ 150–400 | **Versão premium / locais críticos** |
| **HRXL-MaxSonar-WR** | Ultrassônico industrial | IP67 completo | 20 cm – 7,5 m | ±1 mm | R$ 500–700 | Aplicações industriais especiais |

## Justificativas Técnicas
- **Proteção IP67:** significa resistência total à poeira e à imersão temporária em água, essencial para ambientes externos.  
- **GPIOs:** pinos digitais de entrada e saída usados para acionar sensores e ler dados diretamente do microcontrolador.  
- **ADC interno:** módulo do STM32WL que converte sinais analógicos em valores digitais.  
- **Antena externa:** melhora o alcance LoRa, essencial em ruas e praças.  
- **Fonte AC→DC:** aproveita a rede elétrica do poste, eliminando necessidade de baterias.  
- **Bateria Li-Ion (opcional):** pode ser adicionada como backup para curto prazo em falhas de energia.  

## Comunicação e Backend
- **Protocolo:** LoRaWAN.  
- **Topologia:** estrela (várias lixeiras → 1 gateway).  
- **Gateway:** recebe os dados e envia via MQTT/HTTP ao servidor.  
- **Servidor IoT:** The Things Stack ou ChirpStack.  
- **Banco de Dados:** InfluxDB (telemetria) + PostgreSQL (metadados).  
- **Dashboard:** React + Mapbox (mapa, níveis, alertas).  

## Sugestões Futuras
- Sensores de gás (MQ-series).  
- Leitura de peso (HX711 + célula de carga).  
- Painel solar independente.  
- Compactador interno de resíduos.  
- Integração com sistema municipal de coleta.  
