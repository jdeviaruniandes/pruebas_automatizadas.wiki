## Pool de datos a-priori

### Generación de datos

Se generaron archivos .json por medio de Mockaroo, el archivo generado se encuentra en la carpeta [datastores](https://github.com/jdeviaruniandes/pruebas_automatizadas/tree/main/datastore) del reposotorio.

Los archivos generados con su respectiva estructura generada son:

| Archivo        | Contenido                                                            | Generación                                                                                     | 
|----------------|----------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| users.json     | {first_name:string, last_name:string, email:string, password:string} | first_name: "First Name", last_name: "Last Name", email: "Email Address", password: "Password" |
| companies.json | {name:string, url:string, description:string}                        | name: "Company Name", url: "URL", description: "Paragraphs[500,1000]"                          |
| profile.json | {user_name:string, bio_short:string, bio_large:string, number:int}               | user_name: "User Name", bio short: "10 words", bio_large: "30 words", number: "[from 1000000000 to 100000000000]"                          |
| page_newsletter.json | {title_short:string, description:string, title_large:string} | title_short: "at least 1 but no more than 2 words", description: "at least 10 but no more than 15 words", title_large: "at least 100 but no more than 150 words"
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
| E11 | Iniciar sesión como administrador, agregar boletin, indicar nombre menor a 191 caracteres,, decripción y crear | Se utiliza el title_short generado **page_newsletter.json**  como campo title_short  |
| E12 | Iniciar sesión como administrador, agregar boletin, indicar nombre, decripción y cancelar | Se utiliza el title_short generado **page_newsletter.json**  como campo title_short |
| E13 | Iniciar sesión como administrador, agregar boletin, indicar nombre mayor a 191 caracteres, decripción y crear | Se utiliza el title_large generado **page_newsletter.json**  como campo title_large |
| E14 | Iniciar sesión como administrador, editar un newsletter, indicar nombre menor a 191 caracteres y lo publico | Se utiliza el title_short generado **page_newsletter.json**  como campo title_short |
| E15 | Iniciar sesión como administrador, editar un newsletter, indicar nombre mayor a 191 caracteres y lo publico | Se utiliza el title_large generado **page_newsletter.json**  como campo title_large |
| E16 | Iniciar sesión como administrador, crear una pagina, insertar titulo menor a 255 caracteres, descripcion, publicar ahora mismo | Se utiliza el title_short generado **page_newsletter.json**  como campo title_short |
| E17 | Iniciar sesión como administrador, crear una pagina, insertar titulo, descripcion y cancelar | Se utiliza el title_short generado **page_newsletter.json**  como campo title_short |
| E18 | Iniciar sesión como administrador, crear una pagina, insertar titulo mayor a 255 caracteres, descripcion, publicar ahora mismo | Se utiliza el title_large generado **page_newsletter.json**  como campo title_large |
| E19 | Iniciar sesión como administrador, editar una pagina, insertar titulo menor a 255 caracteres y la publico | Se utiliza el title_short generado **page_newsletter.json**  como campo title_short |
| E20 | Iniciar sesión como administrador, editar una pagina, insertar titulo mayor a 255 caracteres y la publico | Se utiliza el title_large generado **page_newsletter.json**  como campo title_large |
| E21 | Como usuario administrador creo un post con un titulo y descripción con titulo menor a 255 caracteres| Se utiliza title y description ambos datos generados de **post.json** para titulo y descripción respectivamente|
| E22 | Como usuario administrador creo un post con un titulo mayor a 255 caracteres | Se utiliza long_text el cual es recortado tomando 256 caracteres y description de **post.json** para titulo y descripción respectivamente|
| E23 | Como usuario administrador ingreso un titulo en formato con caracteres 'naughty' e intento publicar post | Se utiliza naughty y description del archivo **post.json** para titulo y descripción respectivamente |
| E24 | Como usuario administrador ingreso un titulo vacio y una description 10 lineas e intento publicar post  | Se utiliza description de **post.json** para generar únicamente  descripción  |
| E25 | Como usuario administrador filtro los post por publicacados por publicos y cambio nombre a la vista por uno mayor a 255 caracteres|Se utiliza long_text de **post.json** y se recorta para tener un tamaño de 256 caracteres para ingresar nombre  |
| E26 |Como usuario administrador filtro los post por publicacados por publicos y cambio nombre a la vista por un palabra menor a 255 caracteres  | Se utiliza title de **post.json** para generar un nombre|
| E27 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre, guardar cambios y verificar que se haya guardado                             | Se utiliza el user_name generado **profile.json**  como campo user-name                               |
| E28 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre, actualizar la página y verificar que no hayan cambios                        | Se utiliza el user_name generado **profile.json**  como campo user-name                               |
| E29 | Iniciar sesión como administrador, ir a perfil y cambiar la biografia con menos de 200 caracteres, guardar cambios y verificar que se haya guardado       | Se utiliza el bio_short generado **profile.json**  como campo user-bio                          |        
| E30 | Iniciar sesión como administrador, ir a perfil y cambiar la biografia con más de 200 caracteres, intentar guardar cambios y comprobar el error            | Se utiliza el bio_large generado **profile.json**  como campo user-bio                                |
| E31 | Iniciar sesión como administrador, ir a perfil y cambiar la contraseña por una de menos de 10 caracteres, intentar guardar cambios y comprobar el error   | Se utiliza el password generado **profile.json**  como campo user-password                            |
| E32 | Iniciar sesión como administrador, ir a perfil y cambiar el correo por un dato invalido comprobando el error.                                             | Se utiliza el user_name generado **profile.json**  como campo user-email                              |
| E33 | Iniciar sesión como administrador, ir al perfil y cambiar la locación por un dato con más de 200 caracteres, comprobar el error.                          | Se utiliza el bio_large generado **profile.json**  como campo user-location                           |
| E34 | Iniciar sesión como administrador, ir al perfil y cambiar la contraseña por un dato numerico de 10 caracteres, comprobar el error.                        | Se utiliza el number generado **profile.json**  como campo user-password                              |
| E35 | Iniciar sesión como administrador, ir al perfil y cambiar la la página web por un dato no valido (no url), comprobar el error.                            | Se utiliza el user_name generado **profile.json**  como campo user-website                            |
| E36 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre con un dato de 200 caracteres, verifico el error.                             | Se utiliza el user_name generado **profile.json**  como campo user-name                               |