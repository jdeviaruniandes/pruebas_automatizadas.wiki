## Pool de datos a-priori

### Generación de datos

Se generaron archivos .json por medio de Mockaroo, el archivo generado se encuentra en la carpeta [datastores](https://github.com/jdeviaruniandes/pruebas_automatizadas/tree/main/datastore) del reposotorio.

Los archivos generados con su respectiva estructura generada son:

| Archivo        | Contenido                                                            | Generación                                                                                     | 
|----------------|----------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| users.json     | {first_name:string, last_name:string, email:string, password:string} | first_name: "First Name", last_name: "Last Name", email: "Email Address", password: "Password" |
| companies.json | {name:string, url:string, description:string}                        | name: "Company Name", url: "URL", description: "Paragraphs[500,1000]"                          |
| profile.json | {user_name:string, bio_short:string, bio_large:string, number:int}               | user_name: "User Name", bio short: "10 words", bio_large: "30 words", number: "[from 1000000000 to 100000000000]"                          |
### Uso de datos

Se hace el llamado a los archivos que contentgan los datos necesarios para probar, ejemplo:

```jsx
const users = require("/datastore/users.json");
```

```jsx
const user = users[Math.floor(Math.random() * users.length)];
// user.email;
// user.password;
// (...)
```

### Escenarios realizados

| ID  | Escenarios de prueba                                                                                                                                      | Generación de datos                                                                                   |
|-----|-----------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| E01 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por un titulo del website, verificar el cambio en la página principal. | Se utiliza el titulo de un website generado  **companies.json** campo "name"                          |
| E02 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú principal.                                                 | Se utiliza como label del menú el campo "name" y como url el campo "url" de  **companies.json**       |
| E03 | Iniciar sesión como administrador, ir al administrador de navegación y eliminar el último menú de la lista del menú principal.                            | Siempre se utiliza el último menú generado                                                            |
| E04 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú con un label vacio al menú principal                               | Se utiliza como url el campo "url" de  **companies.json**                                             |
| E05 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú principal con url vacia                                    | Se utiliza como label el campo "name" y como campo url el campo "email" de  **users.json**            |
| E06 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por un titulo vacio                                                    | Se utiliza siempre un valor vacio para determinar el titulo                                           |
| E07 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por uno de al menos 500 caracteres de largo                            | Se utiliza como contenido la descripción de la compañia del campo "description" de **companies.json** |
| E08 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú con un label de al menos 500 carácteres de largo                   | Se utiliza como label la descripción de la compañia del campo "description" de **companies.json**     |
| E09 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú secundario.                                                | Se utiliza como label del menú el campo "name" y como url el campo "url" de  **companies.json**       |
| E10 | Iniciar sesión como administrador, ir al administrador de navegación y eliminar el último menú de la lista del menú secundario.                           | Siempre se utiliza el último menú generado                                                            |