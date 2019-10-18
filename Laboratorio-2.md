# **Introducción**
En este informe se dará a conocer la experiencia 2 del laboratorio de robótica. Se describirá brevemente los circuitos programados y realizados. Los circuitos propuestos corresponden y se orientan al encendido de un led con un código normal. Luego otro código con un ciclo for y finalmente integrando un potenciómetro. También se responderán 3 preguntas dadas por el profesor.

# Desarrollo

## 1. Encender y apagar Led

La primera actividad consistió en familiarizarse con los elementos y aprender a conectarlos primeramente. Como es una laboratorio se estableció un método de prueba y error, por lo que investigando se logro aprender a conectar y utilizar los instrumentos. 
Teniendo esto en consideración, se procedió a realizar el siguiente circuito.

![](https://github.com/DonVitorio92/Laboratorio-2---Robotica/blob/master/Esquema%201%20y%202.png)

Para este circuito se utilizo una placa arduino 1, una Protoboard, un led, cables conectores y una resistencia.
Luego de tenerlo correctamente armado se procedió a buscar un código ya hecho. El programa base de arduino, cuenta con códigos ya establecidos. En la parte de archivos, ejemplos, basic se eligió el código Blink ([Código 1](https://github.com/DonVitorio92/Laboratorio-2---Robotica/blob/master/Codigo%201%20-%20Encender%20y%20apagar%20led)). Al código se le modificó el pin que se deseaba utilizar de salida. Luego de haberlo probado al código se le modificó el delay para ver el retraso de tiempo en la señal.

## 2. Encendido de led con variación de intensidad por medio de ciclo "for"

Para este circuito se utilizó el mismo esquema presentado en el circuito anterior. La diferencia esta en el código de programación. Se utilizó un ciclo de repetición como en este caso es el ciclo "for". La intensidad del led comienza en cero, para luego ir incrementándose al máximo. AL llega al valor máximo este ciclo se quiebra y el código pasa a la siguiente linea. En donde el código es al revés. El valor inicial es el máximo y decreciendo hasta el valor cero. Cuando este valor llega a cero el ciclo se quiebra, comenzando de nuevo el primer ciclo. ([Código 2](https://github.com/DonVitorio92/Laboratorio-2---Robotica/blob/master/C%C3%B3digo%202%20-%20%22For%22)).

## 3. Variación de intensidad de led por medio de potenciómetro.

En la realización de este circuito se utilizo la misma base que los circuitos anteriores pero esta vez agregando un potenciómetro como se muestra a continuación.

![](https://github.com/DonVitorio92/Laboratorio-2---Robotica/blob/master/Esquema%203.png)

El potenciómetro es un regulador de intensidad manual. En el código se utilizó analogRead, donde el rango de  lectura es de 0 a 1023. En analogWrite se ha de dividir el valor anterior en 4 por la restricción de rango de operacion que este tiene. El código propuesto por el grupo de trabajo es el siguiente: [Código 3](https://github.com/DonVitorio92/Laboratorio-2---Robotica/blob/master/C%C3%B3digo%203-Potenciometro)

# Preguntas

## ¿Que es un led, como funciona y potencia de funcionamiento?

El LED, acrónimo de “Light Emitting Diode”, o diodo emisor de luz de estado sólido (solid state), constituye un tipo especial de semiconductor, cuya característica principal es convertir en luz la corriente eléctrica de bajo voltaje que atraviesa su chip. Desde el punto de vista físico un LED común se presenta como un bulbo miniaturizado, carente de filamento o de cualquier otro tipo de elemento o material peligroso, con la ventaja sobre otras tecnologías que no contamina el medio ambiente.
El funcionamiento es muy sencillo. Cuando conectamos con polarización directa el diodo led el semiconductor de la parte de arriba permite el paso de la corriente que circulará por las patillas (cátodo y ánodo) y al pasar por el semiconductor, este semiconductor emite luz.
Los led trabajan a tensiones más o menos de 2V. Si queremos conectarlos a otra tensión diferente deberemos conectar una resistencia en serie con él para que parte de la tensión se quede en la resistencia y al led solo le queden los 2V.

## ¿Que es la velocidad reloj?

La velocidad del reloj es aquella que otorga choques eléctricos para que el procesamiento funciones, estos choques suceden en milésimas de segundos. La velocidad del reloj permite que más de un procesamiento a la vez. La velocidad del reloj esta medida en ticks por segundo, normalmente las computadoras tienen una velocidad de por lo menos un gigahertz, la cual mide la velocidad de procesamiento. Un gigahertz hace mil millones de choques por segundo. La velocidad del reloj solo influye en la utilidad y velocidad de ciertos componentes de la unidad de sistemas, pero algunos (como el disco duro) tiene una propia velocidad.


## ¿Que es un oscilador de cristal?

El oscilador de cristal es un componente electrónico capaz de generar una corriente eléctrica con una frecuencia muy precisa, esta frecuencia puede ser utilizada como reloj en una placa electrónica. Cuando sometemos al oscilador de cristal a una determinada tensión el material del oscilador (normalmente un material piezoelectrico como el cuarzo) produce una corriente con una frecuencia determinada y precisa.
La forma que tiene una frecuencia es con flancos de subida y flancos de bajada, si utilizamos los flancos de subida como contador, podemos entender la función de reloj, por ejemplo,  cada número dado de flancos ascendentes del oscilador el procesador ejecutara un número de instrucciones determinado, junto con otros componentes de la misma placa.

# Bibliografia

[Thinkercad](https://www.tinkercad.com/)

[Información Led](https://www.areatecnologia.com/electronica/como-es-un-led.html)

[Información velocidad reloj](https://todosobreprocesadores.wordpress.com/velocidadreloj/)

[Información Oscilador de Cristal](https://www.infootec.net/oscilador-de-cristal/)
