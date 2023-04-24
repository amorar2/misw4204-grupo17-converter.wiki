## Plan de pruebas
### Para la ejecución de las pruebas se realizaron los siguientes steps:

Primero se realizará el login con el endpoint POST /login con las credenciales de un usuario ya existente. Al loguearse se capturará el token JWT que servirá para autenticarse. Con el token capturado se procederá a llamar al endpoint POST /tasks para cargar un arquivo .tar.bz2 para convertirlo en .zip y se espera recibir un https status code 200 para saber que la petición se procesó adecuadamente y una respuesta como el ejemplo acontinuación:

![imagen](https://user-images.githubusercontent.com/111406550/232383495-87338d36-898d-4277-a720-5d40b21c5a0e.png)

Para llamar al endpoint POST /tasks se seguirá las siguientes etapas:

* Duración del step 10s con 5 usuarios simultáneos
* Duración del step 20s con 15 usuarios simultáneos
* Duración del step 20s con 25 usuarios simultáneos
* Duración del step 20s con 35 usuarios simultáneos
* Duración del step 20s con 45 usuarios simultáneos
* Duración del step 20s con 80 usuarios simultáneos
* Duración del step 20s con 100 usuarios simultáneos
* Duración del step 20s con 0 usuarios simultáneos



## Herramientas:
1. Python 3.8 o superior.
2. Flask Framework 1.1.x: micro framework web
3. Flask RESTful
5. Flask Marshmallow
6. Celery
7. Redis
8. Flask JWT Extended
9. Werkzeug
10. PostgreSQ
11. K6
12. Docker Compose

## Diagrama de contexto
![Diagramas - Documento de visión - Modelo de Contexto - Alvaro ](https://user-images.githubusercontent.com/111259182/232382174-104b6f67-79b8-4887-aba1-0003b8691eb9.png)

## Diagrama de concurrencia
![Diagramas - Documento de visión - Copia de W4- concurrencia](https://user-images.githubusercontent.com/111259182/232382131-55589a54-d33c-4d9e-bd39-d78449be3654.png)

## Reporte de ejecucion
![image](https://user-images.githubusercontent.com/2055110/232382526-90fe83aa-ab48-4177-ad28-6b4216d5b4a6.png)
![image](https://user-images.githubusercontent.com/2055110/232382586-f9fac601-8ded-4521-9805-819e82763a87.png)


Maquina:
![image](https://user-images.githubusercontent.com/2055110/232381666-f5d2ccfa-8071-4274-b22b-85abf342b555.png)


## Presentacion:

https://user-images.githubusercontent.com/2055110/232381578-66144b11-859e-40ae-a69a-891468f4818f.mp4






