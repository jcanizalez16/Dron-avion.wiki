## Diseños electrónicos 

Debido a la naturaleza del proyecto, se necestio diseñar dos circuitos electrónicos por separado

![Diagrama control drawio](https://github.com/user-attachments/assets/1b2ce3b8-f034-4bee-84ad-e6f85fc9636b)

este primer circuito corresponde al control remoto, consta de la tarjeta ESP32, un potenciometro, un joystick y dos divisores de voltaje.

los divisores de voltaje estan conectadas a las salidas del joystick, esto para poder pasar el voltaje del rango de 0v-5v, al rango de 0v-3.3v, el cual corresponde al rango de lectura de las entradas analogicas de la ESP 32.

![diagrama electronico dron drawio](https://github.com/user-attachments/assets/ba6b284d-c636-433b-beb4-b78dfdf0ccb0)

El segundo circuito es el correspondiente al que va en el dron. este consta de la ESP32 y un L293D, el cual se encarga de controlar la potencia de los motores de empuje (motores DC). Los pines de salida son los que se usan para controlar los servo motores y para darle energia a los motores de empuje.


## Circuito en PCB

Debido a complicaciones con el grupo con el que se trabajo, no se logro diseñar las PCB's, sim embargo se opto por usar baquelitas para soldar los dos circuitos

![Control](https://github.com/user-attachments/assets/9b0ff445-74a4-47d3-b3fa-e299c1dc3c53)

Esta primera imagen corresponde a la placa que se encuentra en el control. Los elementos señalos con flechas amarillas son los dos reguladores de voltaje, ambos para el joystick. Los elementos señalados de azul, son el potenciometro a la izquierda y el joystick a la derecha

![Dron](https://github.com/user-attachments/assets/7122e9b2-c8a4-455d-b51a-18b971aeb5bb)

Esta segunda imagen corresponde a la placa que se encuentra dentro del dron. los cables señalados de amarillo son los cables de datos, que van hacia los servomotores, los cables señalados de verde son los GND para los servomotores, los cables señalados de rojo, son los que llevan 5V a los servomotores, el elemento señalado de morado es el L293D y el cable señalado de color azul es el cable de alimentacion desde la Power Bank.
