## Objetivo Geral
Desenvolver uma **lixeira inteligente de rua** equipada com sensores capazes de **monitorar a quantidade de lixo depositado** e **enviar os dados para uma plataforma IoT**, permitindo **otimizar o processo de coleta urbana** e reduzir custos operacionais.

O projeto foi dividido em duas etapas:
- **Protótipo acadêmico (funcional):** montagem com componentes acessíveis, fornecidos pela faculdade, para validação do conceito.  
- **Versão real (industrial):** proposta robusta e resistente para uso em ambientes externos, com sensores de grau industrial.

## Descrição do Sistema
A lixeira inteligente realiza o **monitoramento do nível de resíduos** em tempo real, usando um **sensor ultrassônico** que calcula a distância entre a tampa e o topo do lixo.  
Esses dados são processados pelo **microcontrolador ESP32**, que se conecta à internet via **Wi-Fi ou LoRa** e envia as informações para um **dashboard IoT**, onde o nível de ocupação é exibido e alertas são gerados automaticamente.

## Arquitetura Geral
O sistema é dividido em quatro blocos principais:

1. **Aquisição de dados:** sensores.  
2. **Processamento:** ESP32 responsável pela leitura, tratamento e envio dos dados.  
3. **Comunicação:** transmissão via Wi-Fi ou LoRa/4G.  
4. **Visualização:** dashboard com indicadores de status, alertas e histórico de coletas.

## Protótipo Acadêmico (Versão de Laboratório)
Nesta etapa, o foco é testar o funcionamento do sistema e validar a leitura dos sensores.

| Componente | Função | Compatibilidade ESP32 | Justificativa Técnica | Link |
|-------------|---------|------------------------|------------------------|------|
| **ESP32 DevKit V1** | Microcontrolador principal com Wi-Fi integrado | Totalmente compatível | Oferece conectividade sem fio, fácil programação via Arduino IDE e suporte a sensores digitais/analógicos. | [ESP32 DevKit](https://www.espressif.com/en/products/devkits/esp32-devkitc/overview) |
| **Sensor Ultrassônico HC-SR04** | Mede a distância até o lixo | Compatível via GPIO (pinos digitais de entrada/saída usados para conectar sensores e atuadores ao ESP32). | Sensor barato e confiável para protótipos; mede até 4m com boa precisão. | [HC-SR04 Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) |
| **Protoboard + Jumpers** | Conexões elétricas temporárias | Universal | Facilita testes e ajustes de ligações sem solda. | [Protoboard 830 pontos](https://www.filipeflop.com/produto/protoboard-830-pontos/) |
| **Fonte 5V / 2A (ou USB-C)** | Alimenta o circuito | Compatível via VIN ou USB-C (pode ser alimentado tanto por fonte 5V quanto pelo computador via USB-C durante o protótipo). | Garante corrente estável e segura para o ESP32. | [Fonte 5V](https://www.baudaeletronica.com.br/fonte-5v-2a.html) |

## Comparativo Técnico – Sensores Ultrassônicos
| Modelo | Tipo | Proteção | Alcance | Precisão | Custo (BRL) | Indicação |
|:-------|:------|:----------|:---------|:-----------|:-------------|:-----------|
| **HC-SR04** | Ultrassônico comum | Nenhuma (ambiente interno) | 2 cm – 4 m | ±3 mm | R$ 15–25 | **Usado no protótipo acadêmico** |
| **JSN-SR04T (V3)** | Ultrassônico à prova d’água | IP67 (sonda selada e resistente à poeira e à imersão temporária em água) | 20 cm – 4,5 m | ±2 mm | R$ 45–65 | **Usado no protótipo avançado / semi-real** |
| **HRXL-MaxSonar-WR (MaxBotix)** | Ultrassônico industrial | IP67 completo | 20 cm – 7,5 m | ±1 mm | R$ 500–700 | **Recomendado para a versão comercial/urbana real** |

**Explicação:**  
O **HC-SR04** foi escolhido para o protótipo por ser mais acessível e ter boa precisão. Já o **HRXL-MaxSonar-WR** é o ideal em aplicações comerciais — mais robusto, proteção IP67 e com múltiplas saídas de dados (Serial, PWM e Analógica), mas de custo elevado e difícil importação.

## Versão Real (Aplicação Industrial)
Pensada para uso externo, esta versão utiliza componentes **industriais e resistentes à umidade**, garantindo durabilidade e confiabilidade em campo.

| Componente | Função | Justificativa Técnica | Compatibilidade ESP32 | Link |
|-------------|---------|------------------------|------------------------|------|
| **ESP32-WROOM-32U (antena externa – modelo com conector u.FL)** | Microcontrolador principal | Permite usar antena externa para ampliar o alcance do Wi-Fi e reduzir interferências, essencial em áreas abertas. | Totalmente compatível. | [ESP32-WROOM-32U](https://www.espressif.com/en/products/socs/esp32) |
| **Sensor Ultrassônico HRXL-MaxSonar-WR (MaxBotix)** | Mede o nível do lixo | Sensor industrial de alta precisão com encapsulamento IP67, resistente à chuva, vibração e ruído. | Compatível via Serial/PWM/Analógico (formas diferentes de comunicação de dados). | [HRXL-MaxSonar-WR](https://www.maxbotix.com/ultrasonic-sensors/hrxl-maxsonar-wr) |
| **Energia cabeada** | Energizar o sistema| Ideal para uma aplicação de lixos do estado | — | — |
| **Carcaça Metálica IP67 (totalmente selada contra poeira e água)** | Proteção física | Ideal para uso externo; impede entrada de umidade e vandalismo. | — | [Gabinete IP67](https://www.farnell.com/datasheets/1910734.pdf) |

## Conclusão
O projeto da **Lixeira Inteligente IoT** combina **acessibilidade e inovação**, permitindo o **monitoramento remoto e sustentável** de resíduos urbanos.  
A fase acadêmica usa o **HC-SR04** e o **ESP32 DevKit V1** para validar o conceito, enquanto a versão real emprega sensores industriais com **proteção IP67** garantindo durabilidade e eficiência no uso público.
