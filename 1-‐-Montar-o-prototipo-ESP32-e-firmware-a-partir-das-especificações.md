# Montagem do protótipo

# Tutorial de Montagem e Teste do Protótipo SmartLamp com ESP32

O tutorial descreve o processo de montagem e teste de um protótipo de lâmpada inteligente (SmartLamp) utilizando o microcontrolador ESP32, um LED e um sensor de luminosidade (LDR). O projeto foi desenvolvido e programado através do Arduino IDE, utilizando o arquivo `smartlamp.ino`.

## Materiais Necessários
- Placa ESP32
- 1 LED
- 1 Resistor (330 Ohm)
- 1 LDR (Light Dependent Resistor)
- Resistores para o LDR (10 kOhm)
- Cabos jumper
- Protoboard

## Esquema de Montagem
A montagem dos componentes foi feita na protoboard seguindo as conexões abaixo:
- **LED**: Conectamos o anodo (lado mais longo) do LED a um resistor de 330 Ohm. Conecte o outro lado do resistor ao GPIO 23 do ESP32. O catodo (lado mais curto) do LED vai diretamente ao GND (terra) do ESP32.
- **LDR**: Conectamos um lado do LDR a 3.3V do ESP32 e o outro lado a um resistor de 10 kOhm. O outro lado do resistor foi conectado ao GND. Para leitura do LDR, conecte o ponto entre o LDR e o resistor ao GPIO 34 (entrada analógica) do ESP32.

![Diagrama de Montagem](https://drive.google.com/file/d/11wEpXv0hi5QnN7htcYk4tUoGJQq9k2J3/view?usp=sharing)

_****_## Configuração do Arduino IDE
1. Certificamos de que o driver para ESP32 está instalado no seu sistema.
2. Adicionamos o ESP32 à lista de placas no Arduino IDE indo em `Arquivo > Preferências` e inserindo o URL de gerenciamento de placas para o ESP32.
3. Selecionamos a placa ESP32 em `Ferramentas > Placa`.

## Carregamento do Firmware
1. Abrimos o arquivo `smartlamp.ino` no Arduino IDE.
2. Conectamos o ESP32 ao computador via cabo USB.
3. Pressionamos o botão IO0 ao carregar o firmware.
4. Selecionamos a porta correta em `Ferramentas > Porta` e fizemos o upload do código.

## Comandos e Interações via Monitor Serial
- **Comandos Aceitos**:
  - `SET_LED X`: Define a intensidade do LED (0 a 100).
  - `GET_LED`: Retorna a intensidade atual do LED.
  - `GET_LDR`: Retorna a leitura atual do LDR.
- **Respostas**:
  - `RES SET_LED 1`: Sucesso ao ajustar o LED.
  - `RES SET_LED -1`: Comando inválido.
  - `ERR Unknown command`: Comando não reconhecido.
  - `RES GET_LED Y`: Retorna a intensidade do LED.
  - `RES GET_LDR Z`: Retorna a leitura do LDR.

Abrimos o Monitor Serial (`Ctrl+Shift+M`) para interagir com o ESP32 enviando comandos e recebendo respostas.

## Solução de Problemas
- Verifique se todos os componentes estão corretamente conectados conforme o esquema.
- Se o ESP32 não estiver sendo reconhecido, reinstale os drivers e verifique a seleção da porta no Arduino IDE.

## Responsáveis e Contribuições
- **Elias**: Desenvolvimento do código inicial e montagem do circuito.
- **Mathias**: Pesquisa e resolução de problemas relacionados ao driver ESP32 e teste dos comandos no Monitor Serial.




