# Driver Mock - Simulacao do SmartLamp via Sysfs
Este relatório documenta a implementação de um modulo de kernel simples que simula a interface sysfs do SmartLamp sem depender do ESP32 e sem depender do driver USB real.

## 1. Importância de utilizar Mock no desenvolvimento de Software
O uso de mock é importante para o desenvolvimento paralelo pois elimina a dependência entre equipes. Ao invés de ter o desenvolvimento paralisado até a finalização da equipe de módulos e drivers, ele permitiu com que a equipe do Daemon prosseguisse com a implementação, atuando como um substituto temporário no sistema.

## 2. Escrevendo um valor em /sys/kernel/smartlamp/ldr
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b58fe5db-c2c2-4e2f-90f8-2d739dda772e" />

## 3. Lendo um valor escrito em /sys/kernel/smartlamp/ldr
<img width="1920" height="1036" alt="image" src="https://github.com/user-attachments/assets/6fecdf0f-c9b0-4e8e-9f2e-a326e76f65df" />

## 4. Dificuldades Encontradas
Entender como funcionava a busca do arquivo LDR que precisava ser lido na funcao read_int_file usando ponteiro.

## 5. Contribuições dos Integrantes

- Lucas Henry: Desenvolveu as funcoes read_int_file e ldr_to_percent da brightnessd_3_2.
- Luiz Pablo Bezerra da Silva: Responsável pelo ajuste do Makefile bem como pela execução e análise dos resultados dos testes propostos, além da elaboração e publicação deste relatório técnico na Wiki do Github.