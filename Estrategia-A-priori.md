## Pool de datos a-priori

### Generación de datos

Se generaron archivos .json por medio de Mockaroo, el archivo generado se encuentra en la carpeta [datastores](https://github.com/jdeviaruniandes/pruebas_automatizadas/datastore) del reposotorio. 

Los archivos generados con su respectiva estructura generada son:

- users.json

| Archivo                  | Contenido                                                            | Generación                                                                                      | 
|--------------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| users.json               | {first_name:string, last_name:string, email:string, password:string} | first_name: "First Name", last_name: "Last Name", email: "Email Address", password: "Password"  |


### Uso de datos

Se hace el llamado a los archivos que contentgan los datos necesarios para probar:

```jsx
const users = require("datastore/users.json");
```

```jsx
const user = users[Math.floor(Math.random() * users.length)];
// user.email;
// user.password;
// (...)
```

### Escenarios realizados

| ID  | Escenarios de prueba                                                                                                                                      | Generación de datos                                                           |
|-----|-----------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| E01 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por un titulo del website, verificar el cambio en la página principal. | Se utiliza el titulo de un website generado  **companies.json** campo "name"  |

