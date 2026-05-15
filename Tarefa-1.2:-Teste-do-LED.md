<img width="567" height="737" alt="Screenshot_20260515_174210" src="https://github.com/user-attachments/assets/25a23830-fcd7-45c7-a428-99703a325b3c" />

## Tarefa 2.2 - Protocolo de Comunicação e Integração de Hardware

Esta seção documenta a integração do sensor LDR ao Node32S, a resolução de problemas de hardware/software e o código final do protocolo de comunicação.

### 1. Circuito Físico
A montagem foi realizada em uma protoboard utilizando o microcontrolador Node32S, com um LED conectado à porta digital 18 e um sensor LDR conectado à porta analógica 34, estruturados com o divisor de tensão e os resistores de proteção adequados.

![Circuito Montado na Protoboard](1000324214.jpg)

### 2. Dificuldades Encontradas e Soluções Aplicadas

* **Reconhecimento das portas seriais:** A IDE inicialmente não identificava o canal de comunicação correto para realizar o upload do firmware para a placa.
    * *Solução:* Foi feita uma verificação manual das portas seriais ativas no sistema operacional para selecionar a porta COM correta correspondente ao Node32S conectado.
* **Dúvidas em relação ao resistor:** Incerteza sobre o valor ideal de resistência para limitar a corrente do LED de forma segura e estabilizar o divisor de tensão para a leitura analógica do LDR.
    * *Solução:* Foi realizada a análise analógica dos limites do circuito e o dimensionamento dos componentes para garantir a precisão dos dados coletados e a integridade do hardware.

### 3. Contribuições dos Integrantes

* **Pedro Henrique Belota Gadelha:** Responsável pela montagem física do circuito na protoboard, dimensionamento e conexões de hardware, testes práticos de bancada e pela elaboração, estruturação e redação técnica desta documentação na Wiki do GitHub.
* **Miguel Oliveira Moraes de Souza:** Responsável pelo desenvolvimento da solução do código-fonte do firmware, implementação da lógica do protocolo de comandos seriais e configuração do ambiente na Arduino IDE.

### 4. Código-Fonte Final
O firmware abaixo gerencia o recebimento de comandos seriais (`SET_LED`, `GET_LED`, `GET_LDR`, `SET_THRESHOLD`, `GET_THRESHOLD`), controla a intensidade do LED via PWM e realiza o envio periódico dos dados do sensor a cada 2 segundos.

```cpp
// Defina os pinos de LED e LDR
const int ledPin = 18;  
const int ldrPin = 34;

// Variáveis de Controle e Protocolo
int ldrMax = 4000;     
int ledValue = 10;      // Intensidade do LED (0-100)
int thresholdValue = 80; // Valor padrão para ativação automática

// Controle de Tempo (Envio Periódico)
unsigned long lastMillis = 0;
const long interval = 2000; // 2 segundos

void setup() {
    Serial.begin(9600);
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);
    
    ledUpdate(); // Inicia com o valor padrão
}

void loop() {
    // 1. Processamento de Comandos Seriais
    if (Serial.available() > 0) {
        String command = Serial.readStringUntil('\n');
        command.trim();
        if (command.length() > 0) {
            processCommand(command);
        }
    }

    // 2. Envio Periódico do LDR (Tarefa 1.4 - Passo 6)
    unsigned long currentMillis = millis();
    if (currentMillis - lastMillis >= interval) {
        lastMillis = currentMillis;
        Serial.printf("RES GET_LDR %d\n", ldrGetValue());
    }
}

void processCommand(String command) {
    // SET_LED X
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
    // GET_LED
    else if (command == "GET_LED") {
        Serial.printf("RES GET_LED %d\n", ledValue);
    }
    // GET_LDR
    else if (command == "GET_LDR") {
        Serial.printf("RES GET_LDR %d\n", ldrGetValue());
    }
    // SET_THRESHOLD X
    else if (command.startsWith("SET_THRESHOLD ")) {
        int val = command.substring(14).toInt();
        if (val >= 0 && val <= 100) {
            thresholdValue = val;
            Serial.println("RES SET_THRESHOLD 1");
        } else {
            Serial.println("ERR Invalid value"); 
        }
    }
    // GET_THRESHOLD
    else if (command == "GET_THRESHOLD") {
        Serial.printf("RES GET_THRESHOLD %d\n", thresholdValue);
    }
    // Comando Desconhecido
    else {
        Serial.println("ERR Unknown command.");
    }
}

void ledUpdate() {
    ledValue = constrain(ledValue, 0, 100); 
    int pwmValue = map(ledValue, 0, 100, 0, 255);
    analogWrite(ledPin, pwmValue);
}

int ldrGetValue() {
    int rawValue = analogRead(ldrPin);
    int normalized = map(constrain(rawValue, 0, ldrMax), 0, ldrMax, 0, 100);
    return normalized;
}
