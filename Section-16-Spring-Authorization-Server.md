# Set Up Spring Authorization Server

Comenzamos creando un proyecto en Spring Boot con las siguientes características y dependencias:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/af1c62b9-edcc-424c-8c2c-43b33816ef03" />

Cargamos el proyecto en Intellij:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/5b3c0e1c-e80b-4391-bc88-6a1f92cee4bd" />

Comenzamos creando un nuevo package **config** y dentro la clase **ProjectSecurityConfig** con las anotaciones **@Configuration** y **@EnableWebSecurity**:

<img width="1561" height="466" alt="imagen" src="https://github.com/user-attachments/assets/572ee0cd-c3c1-443c-945d-6f5348b0c14c" />

Vamos a la pagina oficial de la documentación de Spring Authorization Server y le damos la opción **Getting Started**:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/da0e4d7c-b873-45a3-ad51-02566ad95dd6" />

En este caso buscamos la opción de configuración usando Beans (Defining Required Components):

<img width="1902" height="600" alt="imagen" src="https://github.com/user-attachments/assets/02a6eb4d-51dc-4c59-a7c9-58d86d70c1cd" />

Copiamos todo su contenido en la clase:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/981804bb-aa8a-499c-bd77-40b6e171ce5f" />

Importamos las clases correspondientes y para la parte de **SecurityContext** lo hacemos de la libreria **com.nimbusds.jose.proc**.

De acuerdo con el código, algunos Beans se generan en un orden dentro del método usando la anotación **@Order**. 

Vemos también que se genera un Bean **UserDetailsService** el cual se usa para tener un usuario en memoria, por ahora lo borramos ya que manejaremos los usuarios por Base de Datos:

<img width="1472" height="572" alt="imagen" src="https://github.com/user-attachments/assets/d4ff7ec4-cbb5-42d5-af05-e55c45b26cfe" />

El método **registeredClientRepository** es para crear un cliente (como hacíamos en Keycloak) pero en memoria. También se podría dejar configurado para que guarde estos clientes en Base de Datos.

El método jwkService se usa para generar los tokens del JWT. Si queremos saber mas información del resto de métodos, podemos ver el resumen al final de la documentación de Spring Authorization Server:

https://docs.spring.io/spring-authorization-server/reference/getting-started.html

<img width="1915" height="600" alt="imagen" src="https://github.com/user-attachments/assets/9e7647fd-3c26-4e70-b440-4958291e519b" />

Finalmente, modificamos el archivo application.properties borrando la propiedad que tiene y agregando las siguientes:

<img width="1918" height="550" alt="imagen" src="https://github.com/user-attachments/assets/48aaa0dd-af5e-46cd-aafd-bee475c38cf9" />

# Client Credentials

Vamos a hacer la configuración de un Cliente usando **Client Credentials**. Para ello, vamos al método registeredClientRepository y hacemos las modificaciones creando un clientId llamado **eazybankapi** el cual le damos un password aleatorio como **ClientSecret** (si se desea se puede colocar con BCrypt el password para que no sea fácil de identificar). En el método de autenticación, colocamos que sea usando una petición Http y en el tipo de autorización configuramos que sea **Client Credentials**. Definimos por medio de una expresión Lambda el tema de los **Scopes** que vienen siendo los roles que le vamos a asignar a nuestro Cliente. Por ultimo, se configura para que el Token generado tenga una duración de 10 minutos y al decirle que es **Self_Contained** le estamos diciendo que sea un token tipo **JWT** y no un tipo Opaque. Se guarda en memoria este cliente:

<img width="1642" height="521" alt="imagen" src="https://github.com/user-attachments/assets/35aa5bb4-c068-4137-a332-dbc88cf72b0a" />


