# Sistema
- **Coletar dados dos sensores**: O ESP32 coleta os dados dos sensores ultrassônicos, e armazena eles localmente durante a interação, para poder formatar e tratar os dados do sensor

- **Enviar informações para o Firebase**: Após coletado e tratado, o ESP envia as informações diretamente para o Firebase, usando a biblioteca do Firebase para o Arduino, usando o protocolo HTTP.

# Web
- **Mostrar as informações**: Mostra as informações de cada lixeira em um "grid", utilizando o protocólo WebSocket para receber as informações em tempo real. As informações que serão exibidas são as seguintes:
  - localização da lixeira;
  - tamanho da lixeira;
  - porcentagem que está preenchida; 

- **Cadastrar novas lixeiras**: Uma página para cadastrar novas lixeiras, com o seu local e tamanho. As informações que serão cadastradas são:
  - Altura da lixeira;
  - Localização da lixeira;