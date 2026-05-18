
<img width="397" height="470" alt="Screenshot_20260515_165716" src="https://github.com/user-attachments/assets/fb1d7424-874b-4373-874a-c58b6dd009f9" />


## Prototipação e Teste do Sensor LDR

Este relatório documenta o processo de montagem, fundamentação teórica e validação prática do Sensor de Luminosidade (LDR) integrado ao Node32S (ESP32), servindo como base de leitura analógica para o ecossistema da SmartLamp.

## 1. Fundamentação Teórica: O Divisor de Tensão

O conversor Analógico-Digital (ADC) integrado do ESP32 é capaz de mensurar exclusivamente variações de diferença de potencial elétrico (tensão em Volts) e não variações diretas de resistência elétrica (Ω). 

Como o LDR (Light Dependent Resistor) varia sua resistência interna de forma inversamente proporcional à intensidade de luz incidente, torna-se obrigatória a implementação de um circuito de **divisor de tensão** utilizando um resistor fixo de 10 kΩ.

Na configuração montada (LDR conectado ao 3.3V e o resistor de 10 kΩ conectado ao GND), a tensão de saída ($V_{out}$) injetada na porta GPIO 34 é calculada pela fórmula:

$$V_{out} = V_{in} \cdot \left( \frac{R_{GND}}{R_{LDR} + R_{GND}} \right)$$

* **Ambiente Iluminado (Muita Luz):** A resistência do LDR ($R_{LDR}$) cai drasticamente. Como resultado, a fração matemática aumenta, fazendo com que $V_{out}$ se aproxime de 3.3V.
* **Ambiente Escuro (Pouca Luz):** A resistência do LDR ($R_{LDR}$) cresce exponencialmente (chegando à escala de Megaohms). Isso derruba a tensão de saída $V_{out}$ para valores próximos a 0V.

Como o ADC do ESP32 opera com uma resolução padrão de 12 bits, essa variação de 0V a 3.3V é digitalizada em uma escala numérica que vai de **0 a 4095**.

---

## 2. Circuito Físico e Conexões

A pinagem e a distribuição dos componentes na protoboard foram consolidadas da seguinte forma:

* **LDR:** Uma extremidade conectada ao pino **3.3V** do Node32S; a outra extremidade conectada diretamente à linha de leitura analógica **GPIO 34**.
* **Resistor de 10 kΩ:** Conectado entre o nó da **GPIO 34** (junto com a saída do LDR) e o pino **GND** da placa.

---

## 3. Código-Fonte de Validação

O trecho de código abaixo gerencia a leitura do sensor através do protocolo estabelecido, aplicando a restrição e o mapeamento proporcional para a saída em percentual.

```cpp
// Definição do pino analógico exclusivo para leitura do ADC
const int ldrPin = 34;
int ldrMax = 4000; // Teto de calibração para mitigar a saturação do ADC

void setup() {
    Serial.begin(9600);
    pinMode(ldrPin, INPUT);
}

void loop() {
    int rawValue = analogRead(ldrPin);
    
    // Normalização dos dados (0 a 100%)
    int normalized = map(constrain(rawValue, 0, ldrMax), 0, ldrMax, 0, 100);
    
    // Exibição no Monitor Serial seguindo o padrão de resposta RES GET_LDR
    Serial.printf("RES GET_LDR %d\n", normalized);
    
    delay(2000); // Intervalo de atualização solicitado pelo protocolo
}
```

---

## 4. Resultados dos Testes no Monitor Serial

Os testes práticos em bancada foram validados através do Monitor Serial da Arduino IDE, registrando com sucesso o comportamento dinâmico do sensor e a alternância dos comandos do protocolo:

### Cenário A: Ambiente com Pouca Luz / Sensor Coberto
Sob baixa incidência de luz, o percentual de luminosidade normalizado aproximou-se de zero, demonstrando a eficácia do resistor de pulldown em escoar a tensão residual para o GND.
```text
RES GET_LDR 3
RES GET_LDR 1
RES GET_LDR 0
RES GET_LDR 0
RES GET_LDR 2
```

### Cenário B: Ambiente com Maior Incidência de Luz (Luz Ambiente / Lanterna)
Ao expor o LDR à iluminação ativa, o firmware respondeu prontamente elevando os valores percentuais indexados na resposta do protocolo.
```text
RES GET_LDR 18
RES GET_LDR 29
RES GET_LDR 29
RES GET_LDR 31
RES GET_LDR 30
RES GET_LDR 22
```

---

## 5. Dificuldades Encontradas e Soluções Aplicadas

* **Incerteza no dimensionamento do resistor:** Inicialmente houve dúvida sobre o valor ideal de resistência para garantir sensibilidade ao circuito sem gerar sobrecorrente. 
    * *Solução:* A análise analógica determinou o uso do resistor de 10 kΩ, que equilibrou o consumo elétrico e garantiu uma excursão de tensão dinâmica ideal dentro dos limites operacionais do pino analógico.
* **Amplitude de leitura comprimida no ambiente de testes:** Durante os testes práticos, observou-se que os valores normalizados atingiram um pico de 31% sob as condições de luz disponíveis em bancada, não deslocando-se por completo até os 100%.
    * *Solução:* Compreendeu-se que o teto por software (`ldrMax = 4000`) exige uma fonte de luz extremamente direta e intensa (saturação do componente) para alcançar a escala máxima do ADC. O comportamento do sensor foi considerado validado, pois respondeu de forma linear e proporcional às variações físicas do ambiente.

---

## 6. Contribuições dos Integrantes

* **Pedro Henrique Belota Gadelha:** Responsável pela montagem física do circuito na protoboard, dimensionamento elétrico do divisor de tensão, conexões físicas de hardware, testes de bancada e pela estruturação técnica e redação desta documentação na Wiki do GitHub.
* **Miguel Oliveira Moraes de Souza:** Responsável pelo desenvolvimento da lógica de firmware, implementação dos parâmetros de calibração/normalização de leitura do ADC e configuração do ambiente operacional na Arduino IDE.