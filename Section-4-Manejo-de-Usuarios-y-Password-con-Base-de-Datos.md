Comenzaremos la ejecución del siguiente comando Docker:

`docker run -p 3306:3306 --name springsecurity -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=eazybank -d mysql`

<img width="1518" height="215" alt="imagen" src="https://github.com/user-attachments/assets/1861584a-3214-44bb-9a5f-eb3e5f8ac23f" />

el nombre del contenedor es springsecurity y la base de datos es eazybank y MySQL es el nombre de la imagen de Docker.

Hacemos la conexión hacia la BD:

<img width="1118" height="848" alt="imagen" src="https://github.com/user-attachments/assets/3c1385f0-46ce-410b-844b-5d3c9b1de512" />

Veremos la base de datos creada:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/0d75a3ad-8a86-42ea-a84a-d956d974c488" />

Al analizar el codigo de Spring Security veremos que existe la clase JdbcUserDetailsManager extiende la clase JdbcDaoImpl la cual si miramos tiene el método loadUserByUsername:

<img width="1430" height="600" alt="imagen" src="https://github.com/user-attachments/assets/98d0f9e9-4c7c-493d-8dd7-ac45f1115a69" />

