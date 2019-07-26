PROTOCOLO DE TRANSMISIÓN DE DATOS I2C

Jhobann steven saavedra , Robinson  jair Orduz


**Contenido**
* Descripción de funcionamiento
* Diagrama de caja negra
* Máquina de estados
* Diagrama de flujo
* Data pad

**Descripción de funcionamiento **
El i2c de sus siglas en ingles (inter integrate circuid)  es un protocolo de comunicación  el cual transfiere los datos de forma serial. Con este protocolo podemos tener varios dispositivos esclavos conectados a uno o a varios maestros 
El protocolo consta de dos terminales por las que se realiza la transmisión , SDA Y SCL.
SDA (serial data) es un de entrada y salida  transmitiendo datos entre el maestro y el esclavo.
SCL(serial clock) es la terminal por la que se enviá la señal de reloj
Se usa la tarjeta NFC PN532
![master-slave i2c](https://teslabem.com/wp-content/uploads/2017/02/Fundamentos-I2C-Maestro-esclavo.jpg)
**ENTRADAS**
* data: dato de 8 bits que se envía.
* clk100mhz: reloj interno de la tarjeta nexys.
* init: se debe mantener en 1 mientras se esté utilizando la tarjeta.
* i_cmd: este bit se pone en 1 para leer y 0 para escribir
* reset: cuando se activa pone en alta impedancia el pin de salida de datos
**SALIDAS**
* o_data : muestra en 8 leds el dato que leyó
* o_status: muestra en 3 bits el estado de la comunicación comenzando en el menos significativo así: bit1, no recibio ack de respuesta a la dirección de esclavo, bit2, no recibio ack de respuesta a dato enviado, bit 3 envío bit de stop
* avail: se leyó un dato y está listo para ser usado
* busy: está ocupado el bus leyendo o escribiendo un dato
* scl: reloj a maximo 400 KHz que coordina la comunicación maestro-esclavo
* vcc: alimenta con 3,3v el periférico NFC
* io_sda: envia y recibe datos entre maestro y esclavo


El protocolo de transmisión  se inicia colocando el enable en 1 , de esta forma es dispositivo se enciende y envía  una señal que  enciende el periférico RFID, el enable está asignado a un interruptor.
El reset está asignado a un pulsador que está en estado 0 y en el mismo se encuentra activo el sda , al pasar el reset a 1 el sda se coloca en un estado de alta impedancia.
El protocolo envía 7 bits que indican la dirección del esclavo y un último bit que indica si se está leyendo o escribiendo  con el bit 1 de lectura y el 0 de escritura, el protocolo envia la direccion 0x24.
Con esto por el puerto sda enviamos un bit de inicio que pone sda en 0 , luego enviamos 8 bits que contienen la dirección del esclavo y el bit de lectura o escritura .
Después el maestro espera una señal de ACK, que es un estado 0.
**DIAGRAMA DE CAJA NEGRA**

**MAQUINA DE ESTADOS**
![m. estados](https://github.com/link1020/i2c/blob/master/WhatsApp%20Image%202019-07-26%20at%2013.10.28.jpeg)

**DIAGRAMA DE FLUJO**
![diagrama de flujo](https://github.com/link1020/i2c/blob/master/flujo.jpeg)


**DIAGRAMA DE CAJA NEGRA**
![caja negra](https://github.com/link1020/i2c/blob/master/cajanegra.jpeg)
**DATA PATH**
![data path](https://github.com/rjorduzg/digital1/blob/master/Selecci%C3%B3n_005.png)

**REFERENCIAS**
* https://es.wikipedia.org/wiki/I%C2%B2C
* https://teslabem.com/nivel-intermedio/fundamentos-del-protocolo-i2c-aprende/