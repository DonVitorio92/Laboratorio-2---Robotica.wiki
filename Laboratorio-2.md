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

