Para realizar a leitura das mensagens enviadas pelo dispositivo USB, foi utilizado um buffer chamado recv_line. Esse buffer é necessário porque os dados podem chegar divididos em várias partes. Assim, em vez de processar cada leitura separadamente, os dados são acumulados até que a mensagem completa seja recebida.

O final da mensagem é identificado pelo caractere '\n' (quebra de linha). Esse caractere funciona como um delimitador, indicando que a mensagem terminou e já pode ser processada corretamente.

### Código Desenvolvido

static int usb_read_serial(void) {
    int ret, actual_size;
    int recv_size = 0;
    int i;
    int value = -1;

    printk(KERN_INFO "SmartLamp: Aguardando resposta do dispositivo...\n");

    memset(recv_line, 0, MAX_RECV_LINE);

    while (1) {

        ret = usb_bulk_msg(smartlamp_device,
                           usb_rcvbulkpipe(smartlamp_device, usb_in),
                           usb_in_buffer,
                           usb_max_size,
                           &actual_size,
                           2000);

        if (ret) {
            printk(KERN_ERR "SmartLamp: Erro na leitura USB (código %d)\n", ret);
            return -1;
        }

        for (i = 0; i < actual_size; i++) {

            if (recv_size < MAX_RECV_LINE - 1) {
                recv_line[recv_size++] = usb_in_buffer[i];
            }

            if (usb_in_buffer[i] == '\n') {
                goto done;
            }
        }
    }

done:
    recv_line[recv_size] = '\0';

    printk(KERN_INFO "SmartLamp: Linha recebida: %s", recv_line);

    {
        char *ptr = strrchr(recv_line, ' ');
        if (ptr && *(ptr + 1) != '\0') {
            if (kstrtoint(ptr + 1, 10, &value) == 0) {
                return value;
            }
        }
    }

    return -1;
}

### Recebimento de valores numéricos
Foram recebidos através do scanf()


### Dificuldades

1. Mensagens chegando incompletas  --> Uso do buffer recv_line
2. Timeout na comunicação  --> Ajuste do tempo de espera
3. Identificação do fim da mensagem -->  Uso do caractere '\n'
4. Extração do número da resposta --> Uso de scanf()



### Participação
Ambos os participantes atuaram de forma conjunta para realizar a tarefa