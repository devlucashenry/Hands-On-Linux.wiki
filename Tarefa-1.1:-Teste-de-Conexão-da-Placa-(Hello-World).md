# Configuração do Ambiente e Relatório de Desenvolvimento - Tarefa 1.1

Bem-vindo à página de documentação do nosso projeto. Abaixo estão detalhadas todas as etapas de configuração da Arduino IDE, mapeamento de hardware, resolução de problemas e a divisão de tarefas da equipe.

---

## 1. Configurações da Arduino IDE

Para a execução deste projeto, a Arduino IDE foi configurada para suportar a arquitetura do microcontrolador utilizado. As especificações de ambiente foram as seguintes:

* **Placa (Board):** `Node32S`
* **Porta (Port):** Selecionada a porta serial correspondente à conexão USB do circuito.
* **Velocidade de Comunicação (Baud Rate):** Configurada em `115200 baud` para garantir a sincronia com a função `Serial.begin(115200)`.

### Mapeamento de Hardware
* **Componente:** LED Externo
* **Pino Utilizado:** `Porta 18` (`pino_led = 18`) configurado como `OUTPUT`.

---

## 2. Validação e Monitor Serial

Após o *upload* do código, o funcionamento e a inicialização do sistema foram validados diretamente através do Monitor Serial da Arduino IDE. O fluxo de saída gerado pelo loop do programa segue exatamente a estrutura observada no terminal:

```text
SmartLamp Conectado! (vindo do loop)
SmartLamp Conectado! (vindo do loop)
SmartLamp Conectado! (vindo do loop)
SmartLamp Conectado! (vindo do loop)
SmartLamp Conectado! (vindo do loop)
```

### Evidência do Monitor Serial
![Monitor Serial](https://github.com/user-attachments/assets/0bfa0c6c-8312-45aa-823e-4fff01ba143f)

---

## 3. Dificuldades Encontradas e Soluções Aplicadas

Durante o processo de *setup* e desenvolvimento, a equipe enfrentou alguns obstáculos técnicos. A tabela abaixo descreve os problemas e como foram mitigados:

| Dificuldade Encontrada | Impacto | Solução Aplicada |
| :--- | :--- | :--- |
| **Compatibilidade da versão do ESP32 na IDE** | Dificuldade em encontrar a versão correta do núcleo do ESP32 dentro da aba ¨Tools¨ do Arduino IDE. | Foi necessário realizar pesquisas sobre qual opção dentro da IDE seria a correspondente de acordo com o modelo. 

---

## 4. Contribuições dos Integrantes

A divisão de tarefas para a realização deste laboratório/projeto foi estruturada da seguinte forma:

* **Pedro Henrique Belota Gadelha:** Responsável pela montagem do circuito físico, conexão do LED na porta 18, testes de hardware e pela estruturação e redação técnica desta documentação na Wiki. Auxiliou no desenvolvimento dos códigos e na configuração do ambiente Arduino IDE.
* **Miguel Oliveira Moraes de Souza:** Responsável pelo desenvolvimento do código-fonte de teste na Arduino IDE utilizando a estrutura correta para o ESP32 e configuração do ambiente. Auxiliou também na montagem do circuito.