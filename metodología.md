1. Instalar las librerías que se requieren para el funcionamiento de la comunicación I2C entre la Raspberry Pi y la pantalla OLED. Para aquello se escriben los siguientes comandos en la terminal: 

`pip3 install adafruit-circuitpython-ssd1306`

`sudo apt-get install python3-pil`

2. Conectar la pantalla OLED a la Raspberry Pi utilizando jumpers hembra-hembra de las siguiente manera:

-El pin SDA de la pantalla va al pin número 3 de la Raspberry Pi (GPIO 2 o I2C1 SDA)

-El pin SCL de la pantalla va al pin número 5 de la Raspberry Pi (GPIO 3 O I2C1 SCL) 

-El pin VCC de la pantalla va al pin número 1 de la Raspberry Pi (3.3 V)

-El pin GND va a cualquier pin GND de la Raspberry Pi como el 6, 9, 14, 20, 25, 30, 34 y 39

![Conexión pantalla OLED con Raspberry Pi](https://www.raspberrypi-spy.co.uk/wp-content/uploads/2018/02/i2c_oled_128x64_raspberry_pi_wiring.png)

3. Después de crear los códigos en Python, abrir la terminal de la Raspberry Pi.  

4. Si las librerías ya fueron instaladas, ejecutar los programas de la siguiente manera:

`python3 nombre_del_archivo.py`

5. Para el código de mensaje en pantalla se pedirá in INPUT el cual se escribirá en la terminal y se imprimirá en la pantalla OLED. 
