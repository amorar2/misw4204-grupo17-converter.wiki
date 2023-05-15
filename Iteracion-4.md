## Video Sustentacion:

https://github.com/amorar2/misw4204-grupo17-converter/assets/2055110/2d7da377-61ae-4852-9847-8ee7ded3944e


# Diagrama de arquitectura
![image](https://github.com/amorar2/misw4204-grupo17-converter/assets/2055110/4cac187e-5359-4cd3-ab10-5d776b6ee4a5)

como diferencias en el diagrama de arquitectura se remueve la dependencia de redis, se remueve celery y se agrega pub sub para comunicacion entre el servicio del api y el worker encargado de realizar la conversion de las imagenes.

tambien se le agrega HPA y se le expone un puerto al worker porque se uso el mecanismo de pub sub de envio de mensajes en lugar del mecanismo de extraccion.

## Escenario 1.
Se deberá definir un escenario donde se pueda probar cuál es la máxima cantidad
de peticiones HTTP por minuto que soporta el API con 30 archivos publicados. Para hacer
pruebas de estrés se sugiere utilizar la herramienta Apache Bench (ab) o JMeter que debe
instalarse en el ambiente de nube (para no sesgar los resultados de la prueba con la latencia
que introduce la red, la máquina de pruebas debe ubicarse en el mismo segmento de red de la
aplicación).
El escenario y los resultados de las pruebas de estrés deberán ser documentados con gráficas
que ilustran cómo se comporta el sistema a medida que el número de usuarios virtuales
accediendo a la aplicación se incrementa hasta llegar al punto de degradar completamente el
rendimiento del sistema.
Restricciones del escenario. En las pruebas de stress el tiempo de respuesta promedio de la
página debe ser de máximo 1.500 ms, si este tiempo no se cumple, se concluye que el sistema
NO soporta la cantidad de peticiones de la prueba. En caso de que durante una prueba se
generen más de un 1% de errores en las peticiones de la prueba, se concluye que el sistema NO
soporta la cantidad de peticiones.

## Analisis Resultados

Esta imagen representa la ejecucion de la prueba durante todo el tiempo
![image](https://github.com/amorar2/misw4204-grupo17-converter/assets/2055110/68629507-f47f-4a3e-b252-662c3f9c22e0)
esta imagen recopila la ejecucion de la prueba durante una ejecucion promedio de menos de 1500 ms, logrando 15 usuarios virtuales como tope antes de comenzar a degradar la aplicacion y el tiempo de respuesta.
![image](https://github.com/amorar2/misw4204-grupo17-converter/assets/2055110/cecff8bc-9188-42bf-ac70-d06bc15852b0)

## Escenario 2.
Se deberá definir un escenario donde se pueda probar cuál es la máxima cantidad
de archivos que pueden ser procesados por minuto en la aplicación. Para hacer pruebas de
estrés se debe utilizar la herramienta Apache Bench (ab) o JMeter que debe instalarse en el
ambiente de nube (para no sesgar los resultados de la prueba con la latencia que introduce la
red, la máquina de pruebas debe ubicarse en el mismo segmento de red de la aplicación). Las
pruebas de estrés deberán realizarse desde otros equipos diferentes a los utilizados para
ejecutar el servidor web y el servidor de base de datos. El escenario y los resultados de las
pruebas de estrés deberán ser documentados con gráficas que ilustran cómo se comporta el
sistema a medida que el número de usuarios convirtiendo archivos se incrementa, hasta llegar
al punto en que el tiempo para iniciar el procesamiento de un archivo enviado por un usuario
supere los 10 minutos (600 segundos).

## Analisis Resultados

Despues de multiples ejecuciones se logra obtener una metricaque sube de 30 peticiones por segundo  y luego de escalar a 3 pods logra subir alrededor de 5--60 conversiones por minuto para no superar el tiempo de espera de una tarea en 10 minutos.

Se evidencia un alto uso de CPU en el proceso de conversion de archivos durante todo el transcurso de la prueba
![image](https://user-images.githubusercontent.com/2055110/236729917-87a76425-cf4e-4dad-8eeb-72d7472aebd3.png)

![image](https://github.com/amorar2/misw4204-grupo17-converter/assets/2055110/c07de0c2-0a2f-44b3-aea4-3d97b35cdb6e)
Esta imagen muestra las metricas del pub sub donde se logra ver que no quedan mensajes por mas de 10 minutos en la cola.

Se concluye que la base de datos postgres muestra consumos muy bajos por debajo del 2-5% de cpu y memoria, el 
![image](https://github.com/amorar2/misw4204-grupo17-converter/assets/2055110/4e569545-2feb-44b0-ac03-d58ed3ca0441)

Se evidencia un incremento en el numero de conexiones que logra probar el funcionamiento del autoscaling en la plataforma.
![image](https://user-images.githubusercontent.com/2055110/236730541-967f2260-743e-4cc4-9b1d-a9b9b3c0044b.png)
