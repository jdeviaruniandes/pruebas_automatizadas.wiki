## Aleatorios

### Generación de datos

Se instala la dependencia de NPM "FakerJS" con `npm install @faker-js/faker --save-dev`.

| Function  | Generación | 
|---------|------------|
| Company | {name: faker.company.name(),url: faker.internet.url(),description: faker.lorem.paragraphs(500),short_description:faker.lorem.paragraphs(1)}      |
| User | {first_name: faker.name.firstName(faker.helpers.arrayElement(['female','male'])),last_name: faker.name.lastName(),email: faker.internet.email(first_name,last_name),password: faker.internet.password(10)}      |

### Uso de datos

Se hace el llamado a faker cada vez que se requiere un recurso y lo genera de forma aleatoria para cada prueba:

```jsx
function getCompany() {
    return {
        name: faker.company.name(),
        url: faker.internet.url(),
        description: faker.lorem.paragraphs(500),
        short_description: faker.lorem.paragraphs(1)
    }
}
function getUser() {
    const gender = faker.helpers.arrayElement(['female','male'])
    const first_name = faker.name.firstName(gender)
    const last_name = faker.name.lastName(gender)
    return {
        first_name,
        last_name,
        email: faker.internet.email(first_name,last_name),
        password: faker.internet.password(10)
    }
}
```
Se mantiene para la obtenición de un dato individual la aleatoriedad:
```jsx
const user = getUser()
// user.email;
// user.password;
// (...)
```
También se hace uso de Faker de manera individual sin seguir un esquema para obtener un dato particular:
```jsx
const title = faker.name.jobTitle()
```
### Escenarios realizados

| ID  | Escenarios de prueba                                                                                                                                      | Generación de datos                                                                                                                    |
|-----|-----------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| E37 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por un titulo del website, verificar el cambio en la página principal. | Se utiliza el titulo de un website generado por faker campo "name"                                                                    |
| E38 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por uno de al menos 500 caracteres de largo                            | Se utiliza como contenido la descripción de la compañia generado por faker                                                            |
| E39 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú principal.                                                 | Se utiliza como label del menú el campo "name" y como url el campo "url" de  la información generada por faker                        |
| E40 | Iniciar sesión como administrador, ir al administrador general y cambiar o agregar el titulo al twitter card                                              | Se utiliza como titulo el "name" de companies y como descripción "short_description" de companies generadas por faker                 |
| E41 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú principal con url tipo correo                              | Se utiliza como label el campo "name" y como campo url el campo "email" de los usuarios generados por faker                           |
| E42 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú con un label de al menos 500 carácteres de largo                   | Se utiliza como label la descripción de la compañia del campo "description" de las compañias generadas por faker                      |
| E43 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú secundario.                                                | Se utiliza como label del menú el campo "name" y como url el campo "url" de la compañias generadas por faker                          |
| E44 | Iniciar sesión como administrador, ir al administrador de navegación secundaria y agregar un menú con un label de al menos 500 carácteres de largo        | Se utiliza como label la descripción de la compañia del campo "description" de las compañias generadas por faker                      |
| E45 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú secundario con url tipo correo                             | Se utiliza como label el campo "name" y como campo url el campo "email" de los usuarios generados por faker                           |
| E46 | Iniciar sesión como administrador, ir al administrador general y cambiamos el metadatos de titulo y descripción en metatitle.                             | Se utiliza como titulo del meta el campo "name" y como descripción el campo "short_description"  de las compañias generadas por faker |
| E47 | Iniciar sesión como administrador, agregar boletin, indicar nombre menor a 191 caracteres,, decripción y crear | Se utiliza el titulo de un jobTitle generado por faker para el campo "title" y paragraph generado por faker para el campo "description"  |
| E48 | Iniciar sesión como administrador, agregar boletin, indicar nombre, decripción y cancelar | Se utiliza el titulo de un jobTitle generado por faker para el campo "title" y paragraph generado por faker para el campo "description" |
| E49 | Iniciar sesión como administrador, agregar boletin, indicar nombre mayor a 191 caracteres, decripción y crear | Se utiliza el titulo de una sentence generado por faker con 192 caracteres para el campo "title" y paragraph generado por faker para el campo "description" |
| E50 | Iniciar sesión como administrador, editar un newsletter, indicar nombre menor a 191 caracteres y lo publico | Se utiliza el titulo de un jobTitle generado por faker para el campo "title" y paragraph generado por faker para el campo "description" |
| E51 | Iniciar sesión como administrador, editar un newsletter, indicar nombre mayor a 191 caracteres y lo publico | Se utiliza el titulo de una sentence generado por faker con 192 caracteres para el campo "title" y paragraph generado por faker para el campo "description" |
| E52 | Iniciar sesión como administrador, crear una pagina, insertar titulo menor a 255 caracteres, descripcion, publicar ahora mismo | Se utiliza el titulo de un jobTitle generado por faker para el campo "title" y paragraph generado por faker para el campo "description" |
| E53 | Iniciar sesión como administrador, crear una pagina, insertar titulo, descripcion y cancelar | Se utiliza el titulo de un jobTitle generado por faker para el campo "title" y paragraph generado por faker para el campo "description" |
| E54 | Iniciar sesión como administrador, crear una pagina, insertar titulo mayor a 255 caracteres, descripcion, publicar ahora mismo | Se utiliza el titulo de una sentence generado por faker con 256 caracteres para el campo "title" y paragraph generado por faker para el campo "description" |
| E55 | Iniciar sesión como administrador, editar una pagina, insertar titulo menor a 255 caracteres y la publico | Se utiliza el titulo de un jobTitle generado por faker para el campo "title" y paragraph generado por faker para el campo "description" |
| E56 | Iniciar sesión como administrador, editar una pagina, insertar titulo mayor a 255 caracteres y la publico | Se utiliza el titulo de una sentence generado por faker con 256 caracteres para el campo "title" y paragraph generado por faker para el campo "description"  |
| E57 | Como usuario administrador creo un post con un titulo y descripción con titulo menor a 255 caracteres | Se utilizan los metodos faker.name.jobTitle() para generar titulo y faker.lorem.paragraph() para la descripción  |
| E58 | Como usuario administrador edito un post publicado con titulo menor a 255 caracteres | Se utilizan los metodos faker.name.jobTitle() para generar titulo y faker.lorem.paragraph() para la descripción  |
| E59 | Como usuario administrador creo un post con un titulo mayor a 255 caracteres | Se utilizan los metodos faker.lorem.sentence(100) para generar titulo y faker.lorem.paragraph() para la descripción  |
| E60 | Como usuario administrador ingreso un titulo menor a 255, luego uno de 256 caracteres e intento publicar post | Se utilizan los metodos faker.lorem.word(5) para generar un titulo corto, faker.random.alphaNumeric(256) para generar un titulo largo y faker.lorem.paragraph(10) para la descripción  |
| E61 | Como usuario administrador ingreso un titulo menor a 255 lo guardo como borrador, luego entro e ingreso un titulo de 255 caracteres e intento publicar post | Se utilizan los metodos faker.lorem.word(5) para generar un titulo corto, faker.random.alphaNumeric(255) para generar un titulo largo y faker.lorem.paragraph(10) para la descripción  |
| E62 | Como usuario administrador ingreso un titulo en formato json e intento publicar post | se crea un objeto json de tres propiedades usando el metodo faker.random.alphaNumeric() usando los valores 6 para propiedad 1,  3 propiedad 2 y 7 propiedad 3 |
| E63 | Como usuario administrador ingreso un titulo vacio y una description 10 lineas e intento publicar post | Se utilizan el metodo faker.lorem.paragraph(10) para la descripción  |
| E64 | Como usuario administrador ingreso un titulo menor a 255 caracteres y una descripcion de una sola palabra mayor con mas de 255 caracteres| Se utilizan los metodos faker.lorem.sentence() para generar titulo y faker.random.alphaNumeric(1000) para la descripción  |
| E65 | Como usuario administrador edito un post dejando titulo vacio y una descripcion de un parrafo | Se utilizan el método faker.lorem.paragraph() para la descripción  |
| E66 | Como usuario administrador filtro los post por publicacados por publicos y cambio nombre a la vista por uno mayor a 255 caracteres | Se utilizan el método faker.random.alphaNumeric(256) para generar nombre  |
| E67 | Como usuario administrador filtro los post por publicacados por publicos y cambio nombre a la vista por un palabra menor a 255 caracteres| Se utilizan el método faker.random.word() para generar nombre  |
| E68 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre, guardar cambios y verificar que se haya guardado                             | Se utiliza el faker.lorem.word() generado por faker como campo user-name                               |
| E69 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre, actualizar la página y verificar que no hayan cambios                        | Se utiliza el faker.lorem.word() generado por faker como campo user-name                               |
| E70 | Iniciar sesión como administrador, ir a perfil y cambiar la biografia con menos de 200 caracteres, guardar cambios y verificar que se haya guardado       | Se utiliza el faker.lorem.words(10) generado por faker como campo user-bio                                |        
| E71 | Iniciar sesión como administrador, ir a perfil y cambiar la biografia con más de 200 caracteres, intentar guardar cambios y comprobar el error            | Se utiliza el faker.lorem.words(30) generado por faker como campo user-bio                                |
| E72 | Iniciar sesión como administrador, ir a perfil y cambiar la contraseña por una de menos de 10 caracteres, intentar guardar cambios y comprobar el error   | Se utiliza el faker.word.adjective(5) generado por faker como campo user-password                            |
| E73 | Iniciar sesión como administrador, ir a perfil y cambiar el correo por un dato invalido comprobando el error.                                             | Se utiliza el faker.lorem.word() generado por faker como campo user-email                              |
| E74 | Iniciar sesión como administrador, ir al perfil y cambiar la locación por un dato con más de 200 caracteres, comprobar el error.                          | Se utiliza el faker.lorem.words(30)  generado por faker como campo user-location                           |
| E75 | Iniciar sesión como administrador, ir al perfil y cambiar la contraseña por un dato numerico de 10 caracteres, comprobar el error.                        | Se utiliza el faker.datatype.number({min:1000000000, max:10000000000}) generado por faker como campo user-password                              |
| E76 | Iniciar sesión como administrador, ir al perfil y cambiar la la página web por un dato no valido (no url), comprobar el error.                            | Se utiliza el faker.lorem.word() generado por faker como campo user-website                            |
| E77 | Iniciar sesión como administrador, ir a perfil e intentar cambiar el nombre con un dato de 200 caracteres, verifico el error.                             | Se utiliza el faker.lorem.word() generado por faker como campo user-name                               |
| E78 | Como usuario administrador creo un Tag con description datos menores a 255 | Se utiliza faker.name.jobTitle() y faker.name.jobType() para generar titulo y descripción respectivamente |
| E79 | Como usuario administrador edito un tag con description datos menores a 255 |Se utiliza faker.name.jobTitle() y faker.name.jobType() para generar titulo y descripción respectivamente|
| E80 | Como usuario administrador creo un tag con description con datos numericos y luego se elimina | Se utiliza faker.random.numeric(15) y faker.random.numeric(15) para generar titulo y descripción respectivamente |
| E81 | Como usuario administrador creo un Tag con titulo igual a 192 caracteres | Se utiliza faker.random.alphaNumeric(192) y faker.random.paragraph() para generar titulo y descripción respectivamente|
| E82 | Como usuario administrador creo un Tag con titulo exactamente igual a 191 caracteres |Se utiliza faker.random.alphaNumeric(191) y faker.random.paragraph() para generar titulo y descripción respectivamente |
| E83 | E83 Como usuario administrador creo un Tag con una descripcion de 500 caracteres | Se utiliza faker.lorem.sentence() y faker.random.alphaNumeric(500) para generar titulo y descripción respectivamente |
| E84 | Como usuario administrador creo un Tag con un formato de color en Hexadecimal valido |  Se utiliza faker.lorem.sentence(), faker.lorem.paragraph() y faker.color.rgb({ prefix: "" }) para generar titulo, descripción y color respectivamente|
| E85 | Como usuario administrador creo un Tag con un formato de color en un formato no valido | Se utiliza faker.lorem.sentence(), faker.lorem.paragraph() y faker.color.human() mas un caracter de "/" al inicio para generar titulo, descripción y color respectivamente|
