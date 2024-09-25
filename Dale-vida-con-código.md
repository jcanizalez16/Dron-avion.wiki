Para programas las ESP-32 se uso el lenguaje MicroPython, y se programaron desde Thonny editor. La ESP-32 del control se le conoce como "maestra", y se encarga de buscar a la otra placa (la escalva), conectarse, leer los datos de las entradas analogas, empaquetar estos datos y enviarlos a la "esclava". Este seria el diagrama de flujo de esta ESP-32.

![Diagrama de flujo control](https://github.com/user-attachments/assets/7cf1bfdf-4fdc-4f45-88df-6e2a8c55a198)

La placa que se encuentra en el dron, la placa "esclava", al iniciar, difine 8 salidas como PWM para controlar los motores y los servomotores, luego se establece como "esclava" en el protocolo ESP-now y se queda esperando a recibir datos, una vez llegan, los desempaqueta, los separa y los transforma en señales PWM para los servomotores y los motores.


![Diagrama de flujo dron drawio](https://github.com/user-attachments/assets/edd7b280-136f-4a81-99db-3a04c286a194)

estos son los codigos completos de cada una de las dos placas; sin embargo, estos codigos se pueden separar en multipes sub codigos, que serian:

-Control de servomotores
-Control de motores DC
-Envio de datos mediante ESP-now
-Recepcion de datos mediante ESP-now

## Control de servomotores

---------------------------------------------------------------------------------------------------------------------------------------------------------
```py
from machine import Pin, ADC, PWM
import time

X = ADC(33) #se definen las entradas analogicas
Y = ADC(32)


servo1 = PWM(Pin(22)) #se definen las salidas PWM
servo1.freq(50) #se define la frecuencia de las salidas PWM

servo2 = PWM(Pin(23))
servo2.freq(50)

X.atten(ADC.ATTN_11DB) # se configura el rango y la resolucion de la lectura
X.width(ADC.WIDTH_9BIT)
Y.atten(ADC.ATTN_11DB)
Y.width(ADC.WIDTH_9BIT)

def interval_mapping(x, in_min, in_max, out_min, out_max): #funciones que transforman un numero de 0-180 en el ciclo util correspodiente a este numero
    return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min

def servo_write(pin, angle):
    pulse_width = interval_mapping(angle, 0, 180, 0.5, 2.5) 
    duty = int(interval_mapping(pulse_width, 0, 20, 0, 1023))     
    pin.duty(duty)

while True:   #bucle principal

    val_X=X.read() #lee la entrada analoga
    val_Y=Y.read()
    
        
    val_servo1=(180-(val_X*180)/511) #transforma la entrada analoga en un numero en el rango 0-180
    val_servo2=((val_X*180)/511)
    
    servo_write(servo1, val_servo1) #pasa el numero de 0-180 a las funciones anteriormente definidad
    servo_write(servo2, val_servo1)
    
    
    print(val_X, ",", val_Y, ",", val_servo1, ",", val_servo2) #muestra los valores de la entrada analoga y el angulo correspondiente
    time.sleep(0.3) #espera 0.3 segundos
```
---------------------------------------------------------------------------------------------------------------------------------------------------------

## Control de motores DC

```py
from machine import Pin, PWM, ADC
import time

CM1=PWM(Pin(32, Pin.OUT)) #define las salidas PWM
CM1.freq(500)  # define la frecuencia de las salidas PWM

CM2=PWM(Pin(33, Pin.OUT))
CM2.freq(500)

Pot= ADC(26) #define la entrada ADC

Pot.atten(ADC.ATTN_11DB)  #calibra el rango y la resolucion de la entrada Analoga
Pot.width(ADC.WIDTH_10BIT)

while True:  #Bucle principal
        read_Pot=Pot.read()  #lee la entrada analoga
        CM1.duty(read_Pot) #pasa la lectura anolaga para definir el ciclo util del PWM
        CM2.duty(read_Pot)
        print(read_Pot) #imprime la entrada analoga
        time.sleep(0.3) #espera 0.3 segundos
```
---------------------------------------------------------------------------------------------------------------------------------------------------------

## Envio de datos mediante ESP-now

```py
import network
from machine import Pin
import espnow
import time



sta = network.WLAN(network.STA_IF)  
sta.active(True)
sta.disconnect()      


esp = espnow.ESPNow() #inicia el protocolo ESP-now
esp.active(True)


peer = b'\xecd\xc9\x90\xf0|' #define la esclava mediante su direccion mac
esp.add_peer(peer)


button_pin = Pin(16, Pin.IN) # define una entrada como digital


while True:  #bucle principal
    if button_pin.value() == 1: #estable un if en base a la entrada digital
        message = "ledOn"        # establece el contenido del mensaje
        print(f"Sending command : {message}") #imprime el mensaje
        esp.send(peer, message) #envia el mensaje a la esclava
    else:                      #else relacionado con el if anterior
        message = "ledOff"     #estable el contenido del mensaje
        print(f"Sending command : {message}") #imprime el mensaje
        esp.send(peer, message)  #envia el mensaje a la esclava
        
    time.sleep(0.3) #espera 0.3 segundos 
```
---------------------------------------------------------------------------------------------------------------------------------------------------------

## Recepcion de datos mediante ESP-now
```py
import network
import espnow
import machine


sta = network.WLAN(network.STA_IF)  
sta.active(True)
sta.disconnect()


esp = espnow.ESPNow() #inicia el protocolo ESP NOW
esp.active(True)

led_pin = machine.Pin(22, machine.Pin.OUT) #define una salida digital

while True: #bucle principal
    _, msg = esp.recv() #espera a recibir el mensaje
    if msg:            
        if msg == b'ledOn':  #establece un if relacionado al contenido del mensaje 
            print("Turning on LED")  #imprime un aviso
            led_pin.on()             #cambia a 1 la salida digital
        elif msg == b'ledOff':      #establece un elif relacionado con el if anterior
            print("Turning off LED") #imprime un aviso
            led_pin.off()           #cambia a 0 la salida digital
        else:                       #establece un else relacionado al if anterior
            print(f"Unknown message! {msg}") #imprime un mensaje
```