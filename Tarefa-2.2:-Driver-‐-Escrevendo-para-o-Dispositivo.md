### Parâmetros USB_BULK_MSG()
* dev->udev → dispositivo USB que receberá os dados.
* usb_sndbulkpipe(...) → define o canal de escrita (endpoint de saída).
* buffer → dados/comando que será enviado.
* len → quantidade de bytes enviados.
* &actual_length → guarda quantos bytes foram realmente transmitidos.
* timeout → tempo máximo de espera pela operação.

### Função implementada ###
static int usb_write_serial(char *cmd, int param) {
    int ret, actual_size;

    printk(KERN_INFO "SmartLamp: Enviando comando: %s %d\n", cmd, param);

    sprintf(usb_out_buffer,"%s %d\n",cmd, param);
    ret = usb_bulk_msg(smartlamp_device,usb_sndbulkpipe(smartlamp_device,usb_out),usb_out_buffer,strlen(usb_out_buffer),&actual_size,1000);
    
    if (ret !=0){
        printk(KERN_ERR "SmartLamp",ret);
        return -1;
    }


O comando \n é necessário pois delimita o fim da linha de comando, permitindo que a máquina perceba onde é o fim do comando.

O maior desafio foi entender a função usb_bulk_msg(), interpretar os parâmetros e ver onde se encaixam.

**Ambos os participantes atuaram de forma conjunta para realizar o desafio