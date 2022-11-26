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
| E81 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por un titulo del website, verificar el cambio en la página principal. | Se utiliza el titulo de un website generado por faker campo "name"                                                                    |
| E82 | Iniciar sesión como administrador, ir al administrador general y cambiar el titulo por uno de al menos 500 caracteres de largo                            | Se utiliza como contenido la descripción de la compañia generado por faker                                                            |
| E83 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú principal.                                                 | Se utiliza como label del menú el campo "name" y como url el campo "url" de  la información generada por faker                        |
| E84 | Iniciar sesión como administrador, ir al administrador general y cambiar o agregar el titulo al twitter card                                              | Se utiliza como titulo el "name" de companies y como descripción "short_description" de companies generadas por faker                 |
| E85 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú principal con url tipo correo                              | Se utiliza como label el campo "name" y como campo url el campo "email" de los usuarios generados por faker                           |
| E86 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú con un label de al menos 500 carácteres de largo                   | Se utiliza como label la descripción de la compañia del campo "description" de las compañias generadas por faker                      |
| E87 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú secundario.                                                | Se utiliza como label del menú el campo "name" y como url el campo "url" de la compañias generadas por faker                          |
| E88 | Iniciar sesión como administrador, ir al administrador de navegación secundaria y agregar un menú con un label de al menos 500 carácteres de largo        | Se utiliza como label la descripción de la compañia del campo "description" de las compañias generadas por faker                      |
| E89 | Iniciar sesión como administrador, ir al administrador de navegación y agregar un menú al menú secundario con url tipo correo                             | Se utiliza como label el campo "name" y como campo url el campo "email" de los usuarios generados por faker                           |
| E90 | Iniciar sesión como administrador, ir al administrador general y cambiamos el metadatos de titulo y descripción en metatitle.                             | Se utiliza como titulo del meta el campo "name" y como descripción el campo "short_description"  de las compañias generadas por faker |
| E91 | Como usuario administrador creo un post con un titulo y descripción con titulo menor a 255 caracteres | Se utilizan los metodos faker.name.jobTitle() para generar titulo y faker.lorem.paragraph() para la descripción  |
