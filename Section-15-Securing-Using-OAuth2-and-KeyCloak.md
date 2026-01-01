
A continuación usaremos el servidor de Keycloak como OAuth2 para que nuestra aplicacion pueda manejar la seguridad:

<img width="1512" height="600" alt="imagen" src="https://github.com/user-attachments/assets/580cc278-8313-4114-a0ec-64934e601dca" />


# Keycloak Server

Comenzamos haciendo la instalacion de Keycloak, en este caso usaremos una imagen de Docker para lo cual ejecutamos el siguiente comando:

`docker run -d -p 7080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.2.5 start-dev`

Veremos que se crea correctamente:

![Docker keycloak Inicio](https://github.com/user-attachments/assets/6b32722d-417b-4aaa-9574-852e030b9a53)

Una vez iniciado, abrimos la consola en el puerto 7080 ya que el 8080 esta siendo usado por nuestra aplicación. Nos logueamos usando el usuario y password **admin**:

<img width="1863" height="600" alt="imagen" src="https://github.com/user-attachments/assets/622ca166-8822-44d2-b90f-b6a739797e37" />

Damos click en Create Realm para crear uno para nosotros:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/213c7506-705a-4d3c-a425-7347b681f828" />

Una vez creado, veremos que estamos ubicados en ese realm:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1de9d59a-c5dc-4447-ab38-a450d93cc9de" />

# Creacion del cliente

La idea es que vamos a usar la siguiente comunicación (**Client Credentials** ya que vamos a comunicarnos entre Backends) para que podamos conectarnos a nuestra App que sera la que tenga los recursos:

<img width="1487" height="600" alt="imagen" src="https://github.com/user-attachments/assets/25b5391f-2b4c-4ebe-9992-ec5583048995" />

En Keycloack sobre el Realm que hemos creado miramos la opción de Clients:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/7fa6aa1e-3756-4c05-a5a4-66fbe25ab2fb" />

Creamos un nuevo Client con las siguientes características:

<img width="1860" height="600" alt="imagen" src="https://github.com/user-attachments/assets/937677bc-c7b8-45b2-84d7-b2744a11fe43" />

Marcamos la opción de **Client authentication** y si miramos las diferentes opciones en el flow, veremos que la que dice **Service Accounts Roles** nos muestra que se usa para el tipo de flujo **Client Credentials** Grant que es el que necesitamos:

<img width="1851" height="600" alt="imagen" src="https://github.com/user-attachments/assets/69648d12-53c2-44ae-808d-a20b83d20640" />

Ignoramos las siguientes opciones y damos click en Save:

<img width="1851" height="600" alt="imagen" src="https://github.com/user-attachments/assets/f31e15b7-1022-4ffe-973d-2c5182d46899" />

Y veremos la confirmación de que nuestro Client fue creado:

<img width="1842" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1eaa71d0-8df7-44f9-b096-87e25763e8ee" />

Si damos click en la pestaña Credentials, veremos que podemos obtener el secret de nuestro Client:

<img width="1852" height="600" alt="imagen" src="https://github.com/user-attachments/assets/eb4f21e7-912e-438b-a063-afc74505f3f2" />

