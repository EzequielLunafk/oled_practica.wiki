# Explicación de los codigos
## Codigo "Nombres de integrantes"
![image](https://github.com/user-attachments/assets/44b11870-90d4-45e8-89aa-64e621b31a48)
* Primero se importan del modulo board los elementos SCL y SDA el cual nos da acceso a los pines de hardware.
* Despues se importa busio el cual nos permite crear una interfaz I2C.
* Del modulo PIL se importa Image, ImageDraw y ImageFont los cuales sirven para crear imágenes, dibujar en ellas y manejar fuentes.
* Se importa el momdulo de adafruit_ssd1306, el cual sirve para el control del display OLED SSD1306.
* Y por ultimpo se importa el modulo de time para tener pausas temporales.

![image](https://github.com/user-attachments/assets/5355da0b-3ce1-4387-b04d-680e57b1db28)
* La primera linea es para crear un objeto usando los pines estándar.
* Despues se inicializa un display OLED SSD1306 de 128x64 píxeles conectado por I2C.

![image](https://github.com/user-attachments/assets/dddad965-02ca-4aae-a2da-1813f28b1b96)
* fill(p) pone todos los pixeles en negro (apagado)
* Y show() es para actualizar el display con la imagen actual, que esta vacia.

![image](https://github.com/user-attachments/assets/0b214064-c0df-4d53-ad6c-e876f96e2352)
* Estas dos líneas son para guardar las dimensiones del display en variables, siendo 128 x 64

![image](https://github.com/user-attachments/assets/5ca722f5-2376-4fcc-932d-cd28173896c1)
* Nos permite crear una imagen monocromática (1) del tamaño del display
* draw permite dibujar 


## Codigo "Mensaje en pantalla"
