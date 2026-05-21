# Daemon - Leitura do LDR e Mapeamento de Brilho
## 1. Qual o papel de um Daemon em sistemas operacionais?
Um Daemon é um programa de computador em sistemas Unix que é executado em segundo plano, operando sem o controle direto de um usuário interativo. Possui a função de garantir que serviços e tarefas essenciais de funcionamento do computador estejam funcionando.

## 2. Leitura do LDR pelo Daemon
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/dd9cbf18-5081-4ed1-a382-75589eb63f59" />

## 3. Alteração do LDR via Mock e reação do Daemon
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/c6154713-6794-4294-b7fc-e0b2e9d105e1" />

## 4. Dificuldades Encontradas
A dificuldade mais crítica encontrada nessa tarefa foi no que tange à função ldr_to_percent(). Tivemos dificuldade.
Alem disso tivemos dificuldade de entender o processo de comunicação e definição da daemon com a mock.

## 5. Contribuição de cada integrante
- Luiz Pablo Bezerra da Silva: Elaboração e implementação da função ldr_to_percent() e redação técnica deste relatório no Wiki.
- Lucas Henry: Elaboração e implementação da função read_int_file() e execução dos testes e compilação final.