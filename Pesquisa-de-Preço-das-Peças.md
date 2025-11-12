
## Objetivo
Realizar uma pesquisa detalhada sobre o **ESP32**, incluindo modelos disponíveis, preços e locais de compra, para definir qual versão será utilizada no protótipo do sistema IoT do projeto **Lixeira Inteligente**.

## Modelos Pesquisados

| Modelo | GPIOs | Conectividade | Memória Flash / RAM | Recursos Extras | Preço Médio (BRL) | Fonte / Loja |
|:--------|:------:|:----------------:|:------------------:|:------------------|:-----------------:|:--------------|
| **ESP32 DevKit V1 (Doit)** | ~30 pinos (varia conforme placa) | Wi-Fi 2.4GHz + BT 4.2 BLE | 4 MB Flash / ~520 KB SRAM | Dual-core 240 MHz, suporte a ADC, PWM, SPI, I²C, UART | **R$ 40 – 60** | [Mercado Livre](https://www.mercadolivre.com.br/esp32-doit-devkit-com-esp32-wroom-32/p/MLB28251016), [RoboCore](https://www.robocore.net/wifi/esp32-wifi-bluetooth?srsltid=AfmBOoq3g0UOQ5jTLLaYFRIAkAOL1pvaeZSpCD1bvU67K7uf03kfP2ZVGlA) |
| **ESP32-WROOM-32U** | ~30 pinos | Wi-Fi 2.4GHz + BT 4.2 BLE | 4 MB Flash / ~520 KB SRAM | Conector u.FL para antena externa (melhor alcance) | **R$ 60 – 80** | [Eletrogate](https://www.eletrogate.com/modulo-wifi-bluetooth-esp32-wroom-32u-ipex?utm_source=Site&utm_medium=GoogleMerchant&utm_campaign=GoogleMerchant&srsltid=AfmBOoqtAS87c680g5TI0oVMgSwVnBSo_v5mhMY6JKODuf9E2Q90AudCrYM) |
| **ESP32-C3** | ~22 pinos | Wi-Fi 2.4GHz + BT 5.0 BLE | 4 MB Flash / ~400 KB RAM | Núcleo RISC-V, consumo reduzido, USB nativo | **R$ 35 – 50** | [MakerHero](https://www.makerhero.com/produto/placa-esp32-c3/?srsltid=AfmBOormvxJD7JzBhT7iFMEYTwgCFox1sKVgTMQ7G9y8MdoYDGgToo8gT1I) |
| **ESP32-S3** | ~34 pinos | Wi-Fi 2.4GHz + BT 5.0 BLE | 8 MB Flash / ~512 KB RAM (varia) | Suporte a IA/ML (TensorFlow Lite), interface de câmera | **R$ 90 – 120** | [UsaInfo](https://www.usinainfo.com.br/esp32/esp32-s3-devkitc-1-n8r2-8mb-flash-com-wifi-e-bluetooth-com-usb-c-8679.html?srsltid=AfmBOoq6VZimPvW5bFJWgw-bcoJN1N-GonttcB1Z91wYcxvP_4LyFjKYMe4) |
| **ESP32-WROVER-B** | ~30 pinos | Wi-Fi 2.4GHz + BT 4.2 BLE | 16 MB Flash / 8 MB PSRAM | Maior memória e desempenho gráfico, ideal para aplicações visuais | **R$ 120 – 160** | [UsaInfo](https://www.usinainfo.com.br/esp32/esp32-wrover-b-wi-fi-e-bluetooth-espressif-ab195-8576.html?srsltid=AfmBOoqgHVsH0UUpRwEUCvJiZtDEUb5CjjwfRzIFUdJPqrE--SeqKWuYaTw) |

## Análise Comparativa

- **Custo-benefício:** o **ESP32 DevKit V1 (Doit)** é o modelo mais equilibrado, com preço acessível, ampla documentação e suporte completo à maioria dos sensores IoT.  
- **Desempenho:** o **ESP32-S3** é o mais poderoso, porém voltado a aplicações com IA ou processamento de imagem.  
- **Conectividade externa:** o **ESP32-WROOM-32U** é ideal para ambientes abertos, graças à antena externa.  
- **Eficiência energética:** o **ESP32-C3** é o mais econômico, mas possui menos GPIOs.  

## Modelo Recomendado

### **ESP32 Doit DevKit com ESP32-WROOM-32**
**Fornecedor:** Mercado Livre – [Caef Eletronics](https://www.mercadolivre.com.br/esp32-doit-devkit-com-esp32-wroom-32/p/MLB28251016)  
**Preço Médio:** R$ 43  
**Tempo de Entrega:** 3 a 7 dias úteis (Brasil)  
**Avaliação:** 4.8 (873 avaliações)  

#### Especificações Técnicas:
- **Arquitetura:** Dual-core Xtensa 32-bit LX6, até 240 MHz  
- **GPIOs disponíveis:** 30 pinos de E/S  
- **Memória:** 4 MB Flash, 520 KB RAM, 448 KB ROM  
- **Conectividade:** Wi-Fi 802.11 b/g/n (2.4GHz) + Bluetooth 4.2 BLE  
- **Tensão de alimentação:** 4.5V – 9V (via VIN / USB)  
- **Interfaces:** UART, SPI, I2C, PWM, ADC, DAC  
- **Criptografia:** AES, SHA, RSA, ECC  
- **Consumo:** até 240 mA com Wi-Fi ativo  
- **Compatibilidade:** IDE Arduino, ESP-IDF, MicroPython  

## Justificativa Técnica
O **ESP32 DevKit V1 (Doit)** foi escolhido por oferecer:
- **Excelente custo-benefício** (menor preço entre as opções completas);
- **Ampla compatibilidade** com sensores usados no projeto (ultrassônico, DHT22, MQ-135, servo motor etc.);
- **Suporte consolidado** na comunidade e fácil integração com o ambiente Arduino IDE;
- **Documentação extensa** e grande disponibilidade em lojas nacionais;
- **Desempenho adequado** para coleta, processamento e envio de dados via Wi-Fi.

## Conclusão
Após a análise comparativa, o modelo **ESP32 Doit DevKit com ESP32-WROOM-32** foi definido como **a melhor opção para o protótipo**.  
Ele oferece **boa performance**, **baixo custo**, **grande disponibilidade no Brasil** e **compatibilidade total** com os sensores e atuadores planejados no projeto IoT.
