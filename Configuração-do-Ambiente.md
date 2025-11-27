# Configuração do Ambiente de Desenvolvimento

Para garantir a padronização do código entre todos os membros do grupo **Automate**, utilizaremos o **Arduino IDE 2.x** e as definições oficiais da Espressif.

## 1. Instalação do Arduino IDE

Ferramenta principal para escrita e upload de código.

### 🪟 Windows
1.  Baixe o instalador (**Win 10 and newer, 64 bits**) no [site oficial](https://www.arduino.cc/en/software).
2.  Execute o arquivo e permita a instalação dos drivers USB.

### 🐧 Linux
1.  Baixe a versão **AppImage 64 bits** no [site oficial](https://www.arduino.cc/en/software).
2.  Dê permissão de execução: `chmod +x arduino-ide_*.AppImage`.
3.  Execute o arquivo.

### 🍎 macOS
1.  Baixe a versão compatível com seu processador (Intel ou Apple Silicon) no [site oficial](https://www.arduino.cc/en/software).
2.  Arraste para a pasta Applications.

---

## 2. Configurando a Placa (ESP32 / ESP8266)

O Arduino IDE não vem configurado nativamente para os microcontroladores que escolhemos na fase de *Levantamento de Peças*.

1.  Abra o IDE e vá em **File > Preferences** (ou *Arduino IDE > Settings* no Mac).
2.  No campo **Additional boards manager URLs**, cole:
    ```text
    https://dl.espressif.com/dl/package_esp32_index.json, http://arduino.esp8266.com/stable/package_esp8266com_index.json
    ```
3.  Vá em **Tools > Board > Boards Manager**.
4.  Busque por **esp32** (por Espressif Systems) e clique em **Install**.

---

## 3. Arduino CLI (Opcional)

Para quem preferir compilar via terminal ou para futuros scripts de automação.

* **Instalação Geral:**
    ```bash
    curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh
    ```
* **Documentação Oficial:** [Arduino CLI Docs](https://arduino.github.io/arduino-cli/latest/)

---

## 🧪 Teste de "Hello World"
Para confirmar que seu ambiente está pronto para o projeto:
1. Conecte o ESP32 via USB.
2. Selecione a placa: **Tools > Board > ESP32 Arduino > DOIT ESP32 DEVKIT V1**.
3. Selecione a porta em **Tools > Port**.
4. Carregue um sketch vazio. Se aparecer "Done uploading", você está pronto.