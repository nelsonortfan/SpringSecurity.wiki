Comenzaremos la ejecución del siguiente comando Docker:

`docker run -p 3306:3306 --name springsecurity -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=eazybank -d mysql`

<img width="1518" height="215" alt="imagen" src="https://github.com/user-attachments/assets/1861584a-3214-44bb-9a5f-eb3e5f8ac23f" />

el nombre del contenedor es springsecurity y la base de datos es eazybank y MySQL es el nombre de la imagen de Docker.

Hacemos la conexión hacia la BD:

<img width="1118" height="848" alt="imagen" src="https://github.com/user-attachments/assets/3c1385f0-46ce-410b-844b-5d3c9b1de512" />

Veremos la base de datos creada:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/0d75a3ad-8a86-42ea-a84a-d956d974c488" />

Al analizar el codigo de Spring Security veremos que existe la clase JdbcUserDetailsManager extiende la clase JdbcDaoImpl la cual si miramos tiene el método loadUserByUsername:

<img width="1430" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1fda4216-57af-493c-81a4-9320ee60a2be" />

Veremos que tiene el query y la localizacion del archivo ddl:

<img width="1630" height="600" alt="imagen" src="https://github.com/user-attachments/assets/b99abf9c-e894-4d4f-8c37-aa1989a3c2b9" />

Y vemos los queries predefinidos en el archivo ddl:

<img width="1781" height="217" alt="imagen" src="https://github.com/user-attachments/assets/15eff1a0-c192-47bc-b6d7-e485b0328020" />

Copiamos esos queries sobre la base de datos cambiando el campo varchar_ignorecase por varchar:

<img width="1915" height="500" alt="imagen" src="https://github.com/user-attachments/assets/ecd33fa6-8e0d-4c58-b368-01e5cd92c283" />



