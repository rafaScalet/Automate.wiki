# Projetos Similares

Aqui, será apresentados projetos similares a Lixeira Inteligente.

## Sistema de Monitoramento de Nível de Lixeiras Aplicado a Cidades Inteligentes
Fonte: https://bdta.abcd.usp.br/directbitstream/68494a95-b979-4032-9aea-10d202d4cb78/Almeida_HenriqueToledo_tcc.pdf

### Descrição
Esse projeto teve como objetivo desenvolver lixeiras inteligentes, que analisam a quantidade de lixo presentes nos recipientes, e enviar para uma aplicação. Os principais objetivos era de que os dispositivos deveriam ter um consumo baixo de energia, uma frequência na atualização de dados de 10 minutos, e uma alta área de cobertura. Foi utilizado um protótipo físico de papelão para os testes.<br/><br/>
Foi utilizado a placa **Heltec WiFi LoRa 32 (V2)**, para realizar a comunicação se utilizando do **protocolo LoRaWAN**, e um **Sensor Ultrassônico HC-SR04**, preso a tampa do recipiente, para detectar o nível de lixo. Para a comunicação, além do protocolo LoRaWAN, se foi utilizado sua estrutura, que se base em: Nós, que serão as lixeiras enviando os registros; Gateways, que vão receber os sinais das lixeiras, e enviar para o Servidor na Internet. Foi Criado antenas utilizando a placa **Heltec WiFi LoRa 32 (V2)** para fazerem esse papel; O Servidor, que realizará o processamento dos dados. Foi utilizado a plataforma **The Things Network** para essa parte; E então, os dados do Servidor são envidados para a aplicação, que vai exibir os dados coletados. Foi utilizado a aplicação **Tago IO**.<br/><br/>
Os testes realizados funcionaram, mas os problemas detectados foram o consumo de energia, fazendo com que fosse necessário criar um 2º Circuito, e a perda de pacotes na hora do envio do sinal para os Gateways, devido ao baixo custo das peças.