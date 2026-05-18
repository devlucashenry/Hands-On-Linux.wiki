
***
Após conectar a ESP na porta serial, foi executado o comando "lsusb" para listar os dispositivos conectados ao computador. Verificou-se que ela estava listada com o vendorID 0x10c4 e o productID 0xea60. Após essa validação, os valores foram inseridos no código juntamente com o baudrate.

A blacklist foi atualizada para que o driver padrão não fosse executado automaticamente, impedindo interferências no funcionamento esperado do ambiente de testes.

Para a criação e o carregamento do driver, foram utilizados os seguintes comandos:

make → gera o arquivo .ko a partir do Makefile e do arquivo .c;
sudo insmod probe_2025.ko → carrega o módulo gerado para o kernel.

Após isso, foi executado o comando "sudo dmesg -w "para validar se o módulo havia sido carregado pelo sistema e verificar seu funcionamento. Com a análise dos logs, foi possível confirmar o funcionamento correto do módulo.

Para descarregar o módulo, foi utilizado o comando "sudo rmmod probe_2025", sendo registrado nos logs que houve o descarregamento do módulo.

Dificuldades: interpretar a saída do comando lsusb e obter os valores hexadecimais. 

<img width="740" height="187" alt="Screenshot_20260513_191324" src="https://github.com/user-attachments/assets/157b7595-5bfc-43f2-b8ca-855942715a02" />


Participantes: João Graça, 