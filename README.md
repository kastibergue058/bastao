# Sistema ESP32 de Pesagem RFID para Bovinos (GA Agro)

Este repositório contém a documentação, firmware e estrutura do **Sistema ESP32 de Pesagem RFID para Bovinos** (projeto *GA Agro / GA_Bastão*). O sistema é uma solução embarcada para leitura automatizada de brincos/tags RFID de bovinos, armazenamento local de cadastros e histórico de pesagens no sistema de arquivos **LittleFS**, e disponibilização de interface web assíncrona e WebSockets para dispositivos móveis via Ponto de Acesso Wi-Fi dedicado.

---

## Funcionalidades Principais

- **Comunicação RFID via UART**: Leitura contínua em `Serial2` (pinos RXD2=16, TXD2=17) a 9600 bps com validação de checksum XOR de quadros de 13 bytes.
- **Ponto de Acesso Wi-Fi Dedicado (SoftAP)**: Rede Wi-Fi própria (`GA_Bastão`) para conexão direta do celular/tablet no curral.
- **Servidor Web Assíncrono & WebSockets**: Servidor `AsyncWebServer` na porta 80 e endpoint WebSocket (`/ws`) para transmissão instantânea de tags lidas.
- **Armazenamento Binário Otimizado (LittleFS)**:
  - Registro de bovinos (`BovinoCompacto`): Estrutura binária compacta de 112 bytes por animal (`/<tag_id>.bin`).
  - Histórico de pesagens (`Pesagem`): Registros sequenciais de timestamp Unix e peso (`/<tag_id>_h.bin`), prevenindo duplicatas no mesmo dia.
- **Interface Web Gzip & Modo de Recuperação**: Carregamento de `/index.html.gz`. Em caso de ausência da interface gráfica no LittleFS, um HTML embutido de recuperação é apresentado para upload via formulário (`/update-html`).
- **Gerenciamento Remoto HTTP**: APIs HTTP para listagem de arquivos, limpeza total e reset de fábrica.

---

## Arquitetura de Hardware e Conexões

### Especificações do Microcontrolador
- **Placa**: ESP32
- **Sistema de Arquivos Flash**: LittleFS

### Mapeamento de Pinos (Pinout)

| Componente | Pino ESP32 | Configuração / Descrição |
| :--- | :--- | :--- |
| **RFID RXD2** | GPIO 16 | Entrada de dados seriais do leitor RFID (`INPUT_PULLUP`, 9600 bps, 8N1) |
| **RFID TXD2** | GPIO 17 | Saída de dados seriais para o leitor RFID |
| **LED Indicador** | GPIO 2 | LED de status (`LED_D2`, pisca 2 vezes a cada tag válida processada) |

---

## Configurações da Rede Wi-Fi

- **Modo**: SoftAP (Access Point)
- **SSID**: `GA_Bastão`
- **Chave de Acesso Wi-Fi**: `123456789_bastao`
- **IP Padrão**: `192.168.4.1`

---

## Estrutura de Dados (C++ Structs)

### Cadastro do Animal (`BovinoCompacto` - 112 Bytes)
```cpp
struct __attribute__ ((packed)) BovinoCompacto {
    char idRfid[16];      // ID da Tag RFID nacional
    char idFerro[20];     // Identificação a fogo / Marca visual
    float peso;           // Último peso registrado (kg)
    char cor[70];         // Pelagem / Cor / Observações
    uint16_t anoNasc;     // Ano de nascimento do animal
};
```

### Histórico de Pesagem (`Pesagem` - 8 Bytes)
```cpp
struct __attribute__ ((packed)) Pesagem {
    uint32_t data;        // Timestamp Unix em segundos
    float peso;           // Peso registrado na ocasião (kg)
};
```

---

## Protocolo de Leitura RFID (Serial2)

O leitor de bastão envia frames seriais de 13 bytes com a seguinte estrutura:

- **Byte 0**: `0xAA` (Header / Byte de início)
- **Bytes 1 a 10**: Dados do payload da tag
- **Byte 11**: Checksum XOR calculada entre os bytes 1 e 10
- **Byte 12**: `0xBB` (Footer / Byte de término)

A ID nacional do animal é extraída a partir dos bytes 6 a 10 (convertida para um inteiro `uint64_t`).

---

## Endpoints e APIs da Aplicação

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| **GET** | `/` | Retorna a interface web comprimida (`/index.html.gz`). Caso não exista no LittleFS, exibe o HTML de recuperação. |
| **POST** | `/salvar` | Salva/atualiza os dados de `BovinoCompacto` e acrescenta o histórico em `Pesagem` (se não for duplicado no mesmo dia). |
| **POST** | `/update-html` | Recebe upload de um novo arquivo `.gz` para atualizar a interface web (`/index.html.gz`) e reinicia o ESP32. |
| **GET** | `/listar` | Lista todos os arquivos e tamanhos gravados na memória Flash (LittleFS). |
| **GET** | `/limpar-tudo` | Apaga todos os arquivos cadastrados no LittleFS. |
| **GET** | `/reset-fabrica` | Formata o sistema de arquivos LittleFS e reinicia a placa ESP32. |
| **WS** | `/ws` | Conexão WebSocket que notifica clientes conectados em tempo real sobre novas tags lidas. |

---

## Arquivos do Pacote de Release (Firmware & Build)

O pacote de lançamento contém os seguintes arquivos compilados no ambiente de desenvolvimento:

- `bastao.ino.merged.bin`: Binário único consolidado para gravação rápida no endereço `0x0`.
- `bastao.ino.bin`: Firmware principal da aplicação.
- `bastao.ino.bootloader.bin`: Bootloader da plataforma ESP32 (gravação no endereço `0x1000`).
- `bastao.ino.partitions.bin`: Tabela de partições compilada do projeto (gravação no endereço `0x8000`).
- `boot_app0.bin`: Imagem inicializadora da partição de aplicação (gravação no endereço `0xe000`).
- `partitions.csv`: Definição de mapeamento das partições do ESP32 em formato texto.
- `flash_args`: Parâmetros de linha de comando e offsets para a ferramenta `esptool.py`.
- `build.options.json`: Opções do compilador e configurações do projeto.
- `sdkconfig`: Configurações de sistema do SDK ESP-IDF.
- `bastao.ino.elf` & `bastao.ino.map`: Arquivos de depuração e mapa de memória da compilação.

---

## Licença e Suporte

Desenvolvido para o ecossistema **DIMAS KASTIBERGUE  k45t1b@gmail.com**. Todos os direitos reservados.
