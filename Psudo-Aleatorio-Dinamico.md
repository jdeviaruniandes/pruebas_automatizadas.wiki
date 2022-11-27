## Pseudo aleatorios dinamicos

### Generación de datos

Se instala la dependencia de NPM "mockaroo" con `npm install mockaroo`, debido a las diversas. Se generaron diferentes accesos para el llamado de los endpoints a partir de las necesidades de las pruebas:

| Schema     | Generación                                                                                     | ApiKey   | 
|------------|------------------------------------------------------------------------------------------------|----------|
| Companies  | name: "Company Name", url: "URL", description: "Paragraphs[500,1000]"                          | 0e9f1540 |


### Uso de datos

Se hace el llamado a los archivos que contentgan los datos necesarios para probar, ejemplo:

```jsx
const Mockaroo = require('mockaroo');
const apiClient = new Mockaroo.Client({apiKey: "0e9f1540"});

let companies = null
let users = null
const amount = 100

async function getUsers() {
    if (!users){
        users = await apiClient.generate({
            count: amount,
            schema: 'Users'
        })
    }

    return users
}

async function getCompanies() {
    if (!companies){
        companies = await apiClient.generate({
            count: amount,
            schema: 'Companies'
        })
    }

    return companies
}
```
Se hacen cambios en el APIkey y en el schema diseñado, se hace una verificación para solo llamar una vez el API por ejecución del archivo.

Se mantiene para la obtenición de un dato individual la aleatoriedad:
```jsx
const user = users[Math.floor(Math.random() * users.length)];
// user.email;
// user.password;
// (...)
```

### Escenarios realizados

| ID  | Escenarios de prueba                                                                                                                                      | Generación de datos                                                                                                                    |
|-----|-----------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| E86 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por un titulo del website, verificar el cambio en la página principal. | Se utiliza el titulo de un website generado por el API campo "name"                                                                    |
| E87 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por uno de al menos 500 caracteres de largo                            | Se utiliza como contenido la descripción de la compañia generado por el API                                                            |
| E88 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú principal.                                                 | Se utiliza como label del menú el campo "name" y como url el campo "url" de  la información generada por el API                        |
| E89 | Iniciar sesión como administrador, ir al administrador general y cambiar o agregar el titulo al twitter card                                              | Se utiliza como titulo el "name" de companies y como descripción "short_description" de companies generadas por el API                 |
| E90 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú principal con url tipo correo                              | Se utiliza como label el campo "name" y como campo url el campo "email" de los usuarios generados por el API                           |
| E91 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú con un label de al menos 500 carácteres de largo                   | Se utiliza como label la descripción de la compañia del campo "description" de las compañias generadas por el API                      |
| E92 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú secundario.                                                | Se utiliza como label del menú el campo "name" y como url el campo "url" de la compañias generadas por el API                          |
| E93 | Iniciar sesión como administrador, ir al administrador de navegación secundaria y agregar un menú con un label de al menos 500 carácteres de largo        | Se utiliza como label la descripción de la compañia del campo "description" de las compañias generadas por el API                      |
| E94 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú secundario con url tipo correo                             | Se utiliza como label el campo "name" y como campo url el campo "email" de los usuarios generados por el API                           |
| E95 | Iniciar sesión como administrador, ir al administrador general y cambiamos el metadatos de titulo y descripción en metatitle.                             | Se utiliza como titulo del meta el campo "name" y como descripción el campo "short_description"  de las compañias generadas por el API |
| E96 | Iniciar sesión como administrador, agregar boletin, indicar nombre menor a 191 caracteres,, decripción y crear | Se utiliza el title_short generado por el API  como campo title_short  |
| E97 | Iniciar sesión como administrador, agregar boletin, indicar nombre, decripción y cancelar | Se utiliza el title_short generado por el API como campo title_short |
| E98 | Iniciar sesión como administrador, agregar boletin, indicar nombre mayor a 191 caracteres, decripción y crear | Se utiliza el title_large generado por el API  como campo title_large |
| E99 | Iniciar sesión como administrador, editar un newsletter, indicar nombre menor a 191 caracteres y lo publico | Se utiliza el title_short generado por el API  como campo title_short |
| E100 | Iniciar sesión como administrador, editar un newsletter, indicar nombre mayor a 191 caracteres y lo publico | Se utiliza el title_large generado por el API  como campo title_large |
| E101 | Iniciar sesión como administrador, crear una pagina, insertar titulo menor a 255 caracteres, descripcion, publicar ahora mismo | Se utiliza el title_short generado por el API como campo title_short |
| E102 | Iniciar sesión como administrador, crear una pagina, insertar titulo, descripcion y cancelar | Se utiliza el title_short generado por el API  como campo title_short |
| E103 | Iniciar sesión como administrador, crear una pagina, insertar titulo mayor a 255 caracteres, descripcion, publicar ahora mismo | Se utiliza el title_large generado por el API  como campo title_large |
| E104 | Iniciar sesión como administrador, editar una pagina, insertar titulo menor a 255 caracteres y la publico | Se utiliza el title_short generado por el API  como campo title_short |
| E105 | Iniciar sesión como administrador, editar una pagina, insertar titulo mayor a 255 caracteres y la publico | Se utiliza el title_large generado por el API  como campo title_large |
| E106 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre, guardar cambios y verificar que se haya guardado                             | Se utiliza el user_name generado por el API como campo user-name                               |
| E107 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre, actualizar la página y verificar que no hayan cambios                        | Se utiliza el user_name generado por el API como campo user-name                               |
| E108 | Iniciar sesión como administrador, ir a perfil y cambiar la biografia con menos de 200 caracteres, guardar cambios y verificar que se haya guardado       | Se utiliza el bio_short generado por el API como campo user-bio                                |        
| E109 | Iniciar sesión como administrador, ir a perfil y cambiar la biografia con más de 200 caracteres, intentar guardar cambios y comprobar el error            | Se utiliza el bio_large generado por el API como campo user-bio                                |
| E110 | Iniciar sesión como administrador, ir a perfil y cambiar la contraseña por una de menos de 10 caracteres, intentar guardar cambios y comprobar el error   | Se utiliza el password generado por el API como campo user-password                            |
| E111 | Iniciar sesión como administrador, ir a perfil y cambiar el correo por un dato invalido comprobando el error.                                             | Se utiliza el user_name generado por el API como campo user-email                              |
| E112 | Iniciar sesión como administrador, ir al perfil y cambiar la locación por un dato con más de 200 caracteres, comprobar el error.                          | Se utiliza el bio_large generado por el API como campo user-location                           |
| E113 | Iniciar sesión como administrador, ir al perfil y cambiar la contraseña por un dato numerico de 10 caracteres, comprobar el error.                        | Se utiliza el number generado por el API como campo user-password                              |
| E114 | Iniciar sesión como administrador, ir al perfil y cambiar la la página web por un dato no valido (no url), comprobar el error.                            | Se utiliza el user_name generado por el API como campo user-website                            |
| E115 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre con un dato de 200 caracteres, verifico el error.                             | Se utiliza el user_name generado por el API como campo user-name                               |
| E116 | Como usuario administrador creo un Tag con description datos menores a 255 | Se utiliza title y description generados por la API para el titulo y la descripción respectivamente|
| E117 | Como usuario administrador creo un Tag con titulo igual a 192 caracteres| Se utlizar long_text y se recorta a 192 caracteres y description ambos datos traidos API para titulo y descripción  |
| E118 | Como usuario administrador creo un Tag con titulo exactamente igual a 191 caracteres | Se utlizar long_text y se recorta a 191 caracteres y description ambos datos traidos API para titulo y descripción  |
| E119 | Como usuario administrador creo un Tag con una descripcion de 500 caracteres |Se utiliza title  y long_text recortado a 500 caracteres de la API para llenar titulo y descripción  |
| E120 | Como usuario administrador creo un Tag con un formato de color en Hexadecimal valido | Se utiliza title, description, color de API para llenar titulo descripción y color, en color se elimina el caracter #|