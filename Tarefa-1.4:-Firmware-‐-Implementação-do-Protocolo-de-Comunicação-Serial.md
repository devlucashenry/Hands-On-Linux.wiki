# Implementação do Firmware e Protocolo de Comunicação

Este relatório documenta a integração final de software do ecossistema SmartLamp, detalhando a arquitetura de comandos seriais e o comportamento dinâmico do firmware carregado no Node32S (ESP32).

## 1. Código-Fonte Completo (`smartlamp.ino`)

O firmware abaixo consolida o controle de concorrência por tempo (não-bloqueante) e o interpretador de strings para gerenciar o protocolo de comunicação via USB-Serial.

```cpp
// Definição dos pinos de hardware
const int ledPin = 18;  
const int ldrPin = 34;

// Variáveis de Controle e Protocolo
int ldrMax = 4000;       // Limite superior de calibração do LDR
int ledValue = 10;       // Intensidade inicial do LED (0-100)
int thresholdValue = 80; // Valor padrão para ativação automática (0-100)

// Controle de Tempo para Envio Periódico (Não-bloqueante)
unsigned long lastMillis = 0;
const long interval = 2000; // Intervalo de 2 segundos

void setup() {
    Serial.begin(9600);
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);
    
    ledUpdate(); // Inicializa o LED com o valor padrão
}

void loop() {
    // 1. Processamento de Comandos Seriais Recebidos
    if (Serial.available() > 0) {
        String command = Serial.readStringUntil('\n');
        command.trim(); // Remove caracteres de escape como \r e \n
        if (command.length() > 0) {
            processCommand(command);
        }
    }

    // 2. Envio Periódico do Estado do LDR (A cada 2 segundos)
    unsigned long currentMillis = millis();
    if (currentMillis - lastMillis >= interval) {
        lastMillis = currentMillis;
        Serial.printf("RES GET_LDR %d\n", ldrGetValue());
    }
}

void processCommand(String command) {
    // Comando: SET_LED X
    if (command.startsWith("SET_LED ")) {
        int val = command.substring(8).toInt();
        if (val >= 0 && val <= 100) {
            ledValue = val;
            ledUpdate();
            Serial.println("RES SET_LED 1");
        } else {
            Serial.println("RES SET_LED -1");
        }
    } 
    // Comando: GET_LED
    else if (command == "GET_LED") {
        Serial.printf("RES GET_LED %d\n", ledValue);
    }
    // Comando: GET_LDR
    else if (command == "GET_LDR") {
        Serial.printf("RES GET_LDR %d\n", ldrGetValue());
    }
    // Comando: SET_THRESHOLD X
    else if (command.startsWith("SET_THRESHOLD ")) {
        int val = command.substring(14).toInt();
        if (val >= 0 && val <= 100) {
            thresholdValue = val;
            Serial.println("RES SET_THRESHOLD 1");
        } else {
            Serial.println("ERR Invalid value"); 
        }
    }
    // Comando: GET_THRESHOLD
    else if (command == "GET_THRESHOLD") {
        Serial.printf("RES GET_THRESHOLD %d\n", thresholdValue);
    }
    // Comando Desconhecido / Inválido
    else {
        Serial.println("ERR Unknown command.");
    }
}

void ledUpdate() {
    ledValue = constrain(ledValue, 0, 100); 
    int pwmValue = map(ledValue, 0, 100, 0, 255); // Conversão de escala para PWM
    analogWrite(ledPin, pwmValue);
}

int ldrGetValue() {
    int rawValue = analogRead(ldrPin);
    int normalized = map(constrain(rawValue, 0, ldrMax), 0, ldrMax, 0, 100); // Conversão para %
    return normalized;
}
```

---

## 2. Métodos de Normalização de Dados

Para garantir que a comunicação com sistemas externos ocorra de forma padronizada em uma escala de **0 a 100%**, o firmware realiza conversões matemáticas de escalas internas de hardware:

### Sensor LDR (Entrada: 0-4095 $\rightarrow$ Saída: 0-100)
O ADC nativo do ESP32 possui resolução de 12 bits (0 a 4095). Contudo, devido à atenuação física nas franjas do sensor, mapeamos o limite prático superior (`ldrMax`) em **4000**. 
1. A função `constrain(rawValue, 0, ldrMax)` garante que nenhuma leitura ruidosa ultrapasse esse teto.
2. A função `map(valor, 0, 4000, 0, 100)` redistribui proporcionalmente a leitura do ADC em uma escala percentual puramente inteira.

### Atuador LED (Entrada: 0-100 $\rightarrow$ Saída: 0-255)
O usuário interage com o comando `SET_LED` informando valores de intensidade de **0 a 100**. Como o controlador de PWM (`analogWrite`) do ESP32 espera um ciclo de trabalho (Duty Cycle) parametrizado em 8 bits, aplicamos a função `map(ledValue, 0, 100, 0, 255)`. Um valor de comando de 50%, por exemplo, é traduzido pelo hardware como um sinal de PWM com nível de escrita de 127.

---

## 3. Validação do Protocolo no Monitor Serial

Os testes executados em bancada comprovaram que o firmware opera de maneira assíncrona, mantendo o envio periódico de telemetria mesmo enquanto interpreta comandos externos:

### Fluxo de Envio Periódico e Interpolação de Comandos
É possível observar as mensagens automáticas do LDR sendo transmitidas rigidamente no intervalo de 2 segundos. Quando o comando de alteração do atuador é enviado pelo usuário, o firmware o processa e responde instantaneamente sem travar a contagem temporal:

```text
RES GET_LDR 0
RES GET_LDR 0
RES GET_LDR 1
RES GET_LDR 2
RES GET_LDR 2
RES SET_LED 1
RES GET_LDR 2
RES GET_LDR 1
```

### Leitura Dinâmica sob Estímulo Luminoso
O registrador acompanhou perfeitamente a variação de luminosidade em tempo de execução, oscilando de valores zerados até picos de maior intensidade conforme a exposição do sensor:

```text
RES GET_LDR 9
RES GET_LDR 15
RES GET_LDR 23
RES GET_LDR 26
RES GET_LDR 8
RES GET_LDR 8
```

---

## 4. Dificuldades Encontradas e Soluções Aplicadas

* **Tratamento de Strings e quebras de linha ocultas:** Inicialmente, o Monitor Serial ou os drivers de envio de pacotes podem acrescentar o caractere de retorno de carro (`\r`) junto à quebra de linha (`\n`). Isso fazia com que as comparações diretas de strings falhassem.
  * *Solução:* Foi adicionada a instrução `command.trim()` logo após a captura serial. Essa função descarta automaticamente espaços em branco e caracteres invisíveis de formatação nas extremidades da String, estabilizando a validação do protocolo.
* **Execução Simultânea (Temporização vs Monitoramento):** O requisito de enviar os dados a cada 2 segundos impedia o uso da função nativa `delay(2000)`, pois ela congelaria o processador, fazendo a placa ignorar comandos enviados via Serial durante esse intervalo.
  * *Solução:* Implementou-se uma estrutura de máquina de estados temporal baseada na função `millis()`. O firmware monitora a contagem de milissegundos da CPU em tempo real e calcula a diferença do tempo anterior, deixando o loop completamente livre e responsivo.

---

## 5. Contribuições dos Integrantes

* **Pedro Henrique Belota Gadelha:** Atuou diretamente na montagem elétrica e estrutural na protoboard, realizou a validação física dos testes de recepção do sinal de PWM no LED e foi encarregado pela formatação textual e publicação deste relatório técnico na Wiki do GitHub.
* **Miguel Oliveira Moraes de Souza:** Responsável pela arquitetura lógica do firmware do SmartLamp, codificação das rotinas de checagem do buffer serial, manipulação de substrings e tratamento aritmético das escalas de dados na Arduino IDE.