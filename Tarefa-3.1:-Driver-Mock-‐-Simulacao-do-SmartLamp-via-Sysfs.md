# Driver Mock - Simulacao do SmartLamp via Sysfs
Este relatório documenta a implementação de um modulo de kernel simples que simula a interface sysfs do SmartLamp sem depender do ESP32 e sem depender do driver USB real.

Antes de mais nada, o uso de mock é importante para o desenvolvimento paralelo pois elimina a dependência entre equipes. Ao invés de ter o desenvolvimento paralisado até a finalização da equipe de módulos e drivers, ele permitiu com que a equipe do Daemon prosseguisse com a implementação, atuando como um substituto temporário no sistema.