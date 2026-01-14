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






