## Diagrama de despliegue

![WhatsApp Image 2023-04-24 at 12 01 46 PM](https://user-images.githubusercontent.com/111259182/234065953-6125436a-ca83-433e-9fe9-633ff5f0bfca.jpeg)

## Resultados pruebas
Se ejecutan las pruebas en el servidor, se logra evidenciar un promedio de maximo 70 usuarios concurrentes antes de comenzar a degradarse la api y obtener tiempos de respuesta mayores a 1500 ms.
**Ejecucion Iteracion 2**
![image](https://user-images.githubusercontent.com/2055110/234062903-d5d43bc7-921a-427b-932a-f38363dd9e99.png)

**Ejecucion Anterior**
![image](https://user-images.githubusercontent.com/2055110/232382526-90fe83aa-ab48-4177-ad28-6b4216d5b4a6.png)

Se logra evidenciar tambien que la cola de mensajes queda con mensajes pendientes por procesar luego de terminar la prueba de carga.
![image](https://user-images.githubusercontent.com/2055110/234063172-cbed81b4-1a61-46d3-8fcb-83e52f55d449.png)

## Conclusiones:
Se evidencia un menor numero de peticiones o usuarios concurrentes, esto se considera debido a que la maquina local donde se ejecutaba tenia mayores recursos que la maquina en gcloud que se elige como una micro instancia, mejorando latencia pero sacrificando cantidad de usuarios a procesar.

Video: 
https://user-images.githubusercontent.com/2055110/234064012-517e3072-2d0e-42b3-92ba-f6778d64fa8a.mp4

Video Resultados:

https://user-images.githubusercontent.com/2055110/234068781-4dc99bf1-97f3-4f13-83bb-86dd26d7f31b.mp4



**Ejecucion y despliegue:**
Se intenta realizar despliegue como codigo, dentro de la carpeta /infrastructure estan la mayoria de los comandos ejecutados desde el CLI de Gcloud para hacer el set up, algunos comandos faltan para la configuracion del servidor NFS que no fue posible hacer de manera automatizada.


