### Projeto 1: Monitoramento B2C (Business-to-Consumer) com App

*   **Nome e/ou fonte do projeto:** Smart Garbage Monitoring System (Instructables).[1]
*   **Descrição resumida:**
    Este projeto foca em uma solução para o usuário final (B2C), onde o objetivo é o monitoramento pessoal conveniente. O sistema utiliza um sensor ultrassônico para medir o nível de lixo dentro da lixeira.[1]
    Os dados de porcentagem de preenchimento são enviados via Wi-Fi para a plataforma Blynk. O usuário pode monitorar o status em tempo real através de um aplicativo móvel, que exibe LEDs virtuais (verde, laranja, vermelho) correspondentes ao nível de preenchimento.[1]
*   **Lixeira real / Protótipo físico / Simulação:**
    **Protótipo físico**. As instruções detalham a montagem dos componentes dentro de um "Recipiente Plástico (Container)" real, utilizando ferramentas como furadeira e pistola de cola quente para a instalação.[1]
*   **Sensores e Microcontroladores:**
    *   **Sensor:** 1x Sensor Ultrassônico (para medir a distância/volume).[1]
    *   **Microcontrolador:** 1x Arduino MKR1000 (que possui conectividade Wi-Fi integrada).[1]
*   **Tipo de conectividade e Protocolo:**
    *   **Conectividade:** Wi-Fi (utilizando a biblioteca `WiFi101`).[1]
    *   **Protocolo:** Protocolo proprietário do Blynk (para comunicação entre o MCU e os servidores do Blynk).[1]
*   **Visualização dos dados:**
    **Aplicativo móvel Blynk**.[1] A interface exibe "LEDs virtuais" para indicar o nível: Verde (0-25%), Laranja (25-65%) e Vermelho (65-100%).[1]
*   **Principais diferenciais ou limitações:**
    *   **Diferencial (Lógica):** O sistema possui uma lógica de gatilho dupla. Um alerta é gerado se o nível ultrapassar 75% **OU** se o lixo (mesmo abaixo de 75%) permanecer na lixeira por mais de 2 dias, visando evitar odores e decomposição.[1]
    *   **Diferencial (Foco):** A arquitetura é totalmente focada na experiência do usuário final (B2C) e na prototipagem rápida via Blynk.[1]
    *   **Limitação:** O protótipo é alimentado por 2 pilhas AA.[1] Sem uma estratégia agressiva de *deep sleep* (sono profundo), a autonomia da bateria seria um grande desafio para a implantação prática.