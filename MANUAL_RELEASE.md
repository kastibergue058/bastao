# Manual de Release e Gravação de Firmware
## Sistema ESP32 de Pesagem RFID para Bovinos (GA Agro)

Este manual descreve o procedimento passo a passo para a gravação do firmware, configuração inicial, atualização da interface Web e operação do sistema de pesagem bovina em placas ESP32.

---

## 1. Conteúdo do Pacote de Release

O diretório de compilação/release contém os seguintes binários e arquivos de sistema:

1. **`bastao.ino.merged.bin`**: Imagem de firmware completa e consolidada (contém Bootloader, Partições, Boot App e Aplicação unificados).
2. **`bastao.ino.bin`**: Imagem executável principal do código da aplicação.
3. **`bastao.ino.bootloader.bin`**: Imagem do Bootloader do ESP32.
4. **`bastao.ino.partitions.bin`**: Tabela binária de partições da memória Flash.
5. **`boot_app0.bin`**: Binário auxiliar para seleção e inicialização da aplicação principal.
6. **`flash_args`**: Arquivo de texto com os offsets de memória e nomes de arquivos para gravação via `esptool.py`.
7. **`partitions.csv`**: Estrutura descritiva das partições de memória (incluindo partição LittleFS).
8. **`sdkconfig` & `build.options.json`**: Metadados de compilação do ESP-IDF e Arduino.
9. **`bastao.ino.elf` & `bastao.ino.map`**: Arquivos de símbolos e mapa de memória para depuração.

---

## 2. Requisitos de Hardware e Software

### Hardware
- Placa de Desenvolvimento ESP32
- Leitor RFID Serial (conectado aos GPIOs 16 e 17)
- LED de indicação no GPIO 2
- Cabo Micro-USB / USB-C para dados

### Software
- Python 3.x instalado
- Ferramenta `esptool.py` (instalar via `pip install esptool`)

---

## 3. Procedimento de Gravação (Flashing)

### Método A: Gravação Rápida Unificada (Recomendado)
Para regravar o ESP32 a partir do zero utilizando o binário consolidado (`bastao.ino.merged.bin`), conecte o ESP32 via USB, identifique a porta serial (ex: `COM3` no Windows ou `/dev/ttyUSB0` no Linux) e execute no terminal:

```bash
esptool.py --chip esp32 --port COM3 --baud 921600 write_flash 0x0 bastao.ino.merged.bin
```

---

### Método B: Gravação Individual por Offsets de Memória
Caso prefira gravar cada partição separadamente (conforme definido no arquivo `flash_args`), execute:

```bash
esptool.py --chip esp32 --port COM3 --baud 921600 --before default_reset --after hard_reset write_flash   0x1000 bastao.ino.bootloader.bin   0x8000 bastao.ino.partitions.bin   0xe000 boot_app0.bin   0x10000 bastao.ino.bin
```

*Nota: Substitua `COM3` pela porta serial em uso no seu sistema.*

---

## 4. Conexão Inicial à Rede Wi-Fi

1. Após concluir a gravação do firmware, reinicie a placa ESP32.
2. No celular ou computador, busque por redes Wi-Fi e conecte-se a:
   - **SSID**: `GA_Bastão`
   - **Chave de Acesso**: `123456789_bastao`
3. O servidor web estará acessível no endereço IP padrão: **`http://192.168.4.1/`**.

---

## 5. Instalação e Atualização da Interface Web (`index.html.gz`)

Como a memória LittleFS estará formatada ou vazia na primeira inicialização, ao acessar `http://192.168.4.1/`, o sistema exibirá a página **GA Agro - Recuperação**.

### Procedimento de Upload:
1. Acesse `http://192.168.4.1/` no navegador.
2. No formulário de recuperação, selecione o arquivo compilado da interface web (`index.html.gz`).
3. Clique em **Atualizar Interface (.gz)** (o arquivo será enviado para a rota `/update-html`).
4. O servidor responderá com `"Upload Concluido. Reiniciando..."` e reiniciará o microcontrolador após 1 segundo.
5. Aguarde o reinício e recarregue a página `http://192.168.4.1/` para acessar a interface completa do sistema.

---

## 6. Operação e Manutenção Remota

- **Listar Arquivos na Memória Flash**: Acesse `http://192.168.4.1/listar` para checar os arquivos binários gravados no LittleFS.
- **Apagar Registros**: Acesse `http://192.168.4.1/limpar-tudo` para remover todos os arquivos do LittleFS.
- **Reset de Fábrica**: Acesse `http://192.168.4.1/reset-fabrica` para formatar a partição LittleFS e reiniciar o sistema.
