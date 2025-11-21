Los ataques relacionados con CORS y CSRF se relacionan mas con las aplicaciones Web que se usan a través de un navegador.

# Setup Angular

Antes de comenzar, debemos inicializar el Front End en Angular. Bajamos la App del Front end del repo del curso (lo dejamos también en este link [APP Angular](https://github.com/nelsonortfan/SpringSecurity/tree/main/FrontAngular8/bank-app-ui)) y ejecutamos el comando `npm install`:

<img width="1918" height="700" alt="Instalacion 1" src="https://github.com/user-attachments/assets/d3cc9803-95e3-4fe9-951c-7baf0883a5f5" />

Luego, ejecutamos el comando `npm install -g @angular/cli` para que pueda inicializarse la App:

<img width="1492" height="292" alt="instalacion 2 para ng serve" src="https://github.com/user-attachments/assets/6a3aae91-52c9-459f-9fb4-f4541a076171" />

Iniciamos la App con el comando `ng serve`:

<img width="1412" height="650" alt="inicio server 3" src="https://github.com/user-attachments/assets/91c63745-7a7d-4808-aea3-10ee7133baa2" />

Se vera la siguiente App ejecutada:

<img width="1918" height="600" alt="Inicio App 4" src="https://github.com/user-attachments/assets/15090ae7-8162-42b1-ad2a-95a2b62edda1" />

# Setup Base de Datos

Para la App del Backend, necesitamos limpiar la BD y ejecutamos los Scripts SQL del siguiente link: [SQL](https://github.com/nelsonortfan/SpringSecurity/blob/main/springsecsection8/src/main/resources/sql/scripts.sql)

<img width="1918" height="600" alt="BD 5" src="https://github.com/user-attachments/assets/b8b2c051-5329-4c3e-8a17-72cf464d913c" />

# Issue CORS

Iniciamos la App del [Backend](https://github.com/nelsonortfan/SpringSecurity/tree/Section.8.0/springsecsection8) y tratamos de acceder desde Postman al endpoint de /notices:

<img width="1918" height="600" alt="Postman 7" src="https://github.com/user-attachments/assets/9679a3cf-b494-411d-959a-566d115f28e8" />

Sin embargo, si hacemos lo mismo desde la UI no tendremos respuesta. Si vemos la consola de desarrollo del navegador, vemos que se presenta el error de CORS que es la proteccion que brinda el navegador:

<img width="1918" height="600" alt="Error CORS 6" src="https://github.com/user-attachments/assets/75625a11-2306-43fc-a102-ed872a9ed94c" />

# Solución Issue CORS

Modificamos la clase de configuración de seguridad para que acepte solo la url de Angular. Lo hacemos primero en la clase de profile default:

<img width="1917" height="600" alt="clase default seguridad 8" src="https://github.com/user-attachments/assets/9366a90f-d5dd-41b1-9169-260e441d4ba8" />

Copiamos el mismo cambio del código para el profile PRD:

<img width="1918" height="600" alt="clase prod seguridad 9" src="https://github.com/user-attachments/assets/5f8c818c-eefd-4d73-9e73-14eb43bd6b5e" />

Subimos de nuevo la App, y esta vez desde la UI vemos que se ve la información y ya no hay error CORS:

<img width="1918" height="600" alt="Cors solucionado 10" src="https://github.com/user-attachments/assets/b69dd64c-806c-4ad5-be08-e731b426752f" />

Si vemos en Network y en el name notices podemos ver los datos del Header:

<img width="1918" height="600" alt="consola web cors network 11" src="https://github.com/user-attachments/assets/ea65367a-21ea-4f32-8a50-b39cc74ffc3c" />

<img width="1918" height="400" alt="consola web cors network  response header 13" src="https://github.com/user-attachments/assets/da82c20b-23ec-4ab7-bccb-b7fe859aacf1" />

de igual forma podemos ver la respuesta del Body del backend:

<img width="1918" height="600" alt="consola web cors network  response body 12" src="https://github.com/user-attachments/assets/ee0add45-e5c6-4d92-b619-d920c0cd7c0d" />






