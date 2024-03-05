## Decisiones de implementación 

### Lenguaje de Programación
El lenguaje de programación utilizado para el desarrollo del backend para la aplicación de maridaje de comidas es **JavaScript**. Esto apoyado del motor **Node.JS** para realizar la construcción y ejecución de la aplicación. La decisión de utilizar este stack se justificó a partir de la popularidad que tiene en el desarrollo web, lo que lo hace un stack robusto, altamemente probado y con abundantes recursos de documentación y soprte que facilitan el proceso de desarrollo.

### Frameworks/Toolkits/Dependencies 
1) Se utilizó el framework de **Express** para construir el API que conecte con la aplicación y sirva datos de forma consistente. 
2) Además, se planteó usar **Morgan** para generar *logs* de las solicitudes recibidas por el API.
3) Para la comunicación con el API de OpenAI para el módulo de generación de respuesta mediante una inteligencia, se usa el módulo de node: **openai**.
4) También, se utilizó **Swagger** para generar la documentación respectiva a cómo consumir los recursos del API, para uso interno del equipo y también para compartirlo con terceros.

### Tecnología
Se mantendrá el código fuente bajo control de versiones mediante **git**. Además, se utilizará **Docker** para manejar un container donde se alojará la aplicación, con el fin de permitir una mayor portabilidad y facilitar el proceso de hosteo del API en alguna plataforma Cloud o ambiente local. Se utilizará **Node.js** como entorno de ejecución que permite ejecutar código **JavaScript** en un ambiente de servidor. 

### URL request
Se tomó la decisión de utilizar una subcarpeta `/recommendation` y un recurso en todos los URL para permitir la escalabilidad de la API, ya que en el futuro se plantea la posibilidad de expandir el alcance del servicio, y no solo generar recomendaciones de maridaje, sino también aspectos como recetas de comidas. Esto implicaría tener que utilizar una subcarpeta diferente para estas variantes de recursos.

![request](https://github.com/LuisPeMoraRod/SOA-Project1/assets/85594834/ef67533e-903a-4ebf-bbe9-46f3a8486563)

### Estándares de programación: 
1) Se acordó utilizar la convención de **camelCase** para el nombramiento de variables y funciones. 
2) Para el nombramiento de variables globales y constantes, se utiliza el modelo **UPPERCASE**.
3) Siempre colocar espacios alrededor de los operadores `(= + - * /)`, y después de las comas, e.g.:
```
let x = y + z;
const myArray = ["Volvo", "Saab", "Fiat"];
```
4) Para declaraciones simples, siempre terminar con punto y coma, e.g.:
```
const cars = ["Volvo", "Saab", "Fiat"];

const person = {
  firstName: "John",
  lastName: "Doe",
  age: 50,
  eyeColor: "blue"
};
```
5) Reglas generales para declaraciones complejas (compuestas):
    - Colocar el corchete de apertura al final de la primera línea.
    - Usar un espacio antes del corchete de apertura.
    - Colocar el corchete de cierre en una nueva línea, sin espacios iniciales.
    - No terminar una declaración compleja con un punto y coma.
```
for (let i = 0; i < 5; i++) {
  x += i;
}
```
6) Reglas generales para declaración de objetos:
    - Colocar el corchete de apertura en la misma línea que el nombre del objeto.
    - Usar dos puntos más un espacio entre cada propiedad y su valor.
    - Usa comillas alrededor de los valores de tipo cadena, no alrededor de los valores numéricos.
    - No agregar una coma después del último par propiedad-valor.
    - Colocar el corchete de cierre en una nueva línea, sin espacios iniciales.
    - Terminar una definición de objeto con un punto y coma.
```
const person = {
  firstName: "John",
  lastName: "Doe",
  age: 50,
  eyeColor: "blue"
};
```
7) Para facilitar la lectura y mantenimiento del código, se recomienda evitar líneas con un número mayor a 80 caracteres.
8) Para el desarrollo del sistema, se insta a utilizar buenas prácticas de programación que vayan acorde a los principios SOLID, así como patrones de diseño y soluciones estandarizadas en la industria que ya hayan sido ampliamente probadas.

Para facilitar el cumplir con lineamientos de estilo de código, es altamente recomendado utilizar alguna extensión (en caso de utilizar VSCode, como editor de código) que automatice la generación del formato requerido para el código. Una extensión que cumple con estas funciones es [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode).

### Layout del código
Se mantendrá todo el código fuente en el directorio “src” ubicado en la raíz del repositorio. Dentro de este directorio, se ubicarán 6 directorios hijos: 

* Constants: En este directorio se mantienen archivos .js con valores constantes para la utilización en el resto del código fuente. 

* Controllers: Dentro de este directorio se encuentra la lógica de negocios para los request del API, por medio del cual hará las consultas necesarias a respuestas predeterminadas, inteligencia artificial o servicios externos. 

* Errors: Dentro de este directorio encuentra la lógica de manejo de errores utilizada por el router, esto con el fin de atrapar los errores genéricos como 400 Bad Request antes de que lo manejen los controllers. 

* Helpers: En este directorio se encuentra lógica utilizada por todos los controllers, por ejemplo la escritura del response se encuentra en helpers.  

* Models: En el directorio de modelos se podrán encontrar datos en un archivo .json que hacen la referencia al maridaje entre diferentes alimentos. Este archivo será consultado por un controlador para así retornar las recomendaciones predefinidas. 

* Routers: En este directorio se podrá encontrar la lógica de enrutamiento entre los requests del usuario y el camino correcto para encontrar la respuesta deseada. Esta lógica escogerá el controlador, dependiendo de un parámetro insertado por el usuario, que deberá manejar el request para así retornar una respuesta idónea. 

## OpenAPI
Puede acceder a la documentaión de OpenAPI por medio de este link:
http://soa41d-project1.eastus.azurecontainer.io/sw/

## Decisiones de infraestructura 

La infraestructura del proyecto está diseñada en torno a una REST API pensado para ser ligero, eficiente y escalable desarrollada con Node.js y Express. Para asegurar que la aplicación sea portable y consistente en diferentes entornos, se encapsuló dentro de contenedores Docker. El Dockerfile utilizado para crear imágenes se basa en `node:21-alpine`, elegido por su huella mínima e inclusión de características esenciales de Node.js. Esta configuración no solo agiliza el proceso de desarrollo, sino que también simplifica el despliegue y escalado de nuestra aplicación. Las imágenes generadas desde el Dockerfile incluyen todas las dependencias necesarias y el código de la aplicación, listas para ser ejecutadas en cualquier entorno que soporte Docker.

Además, para automatizar el proceso de construcción de imágenes Docker y su despliegue, se implementó un pipeline CI/CD, orquestrado por **GitHub Actions**. El pipeline consiste en varios pasos, comenzando con la verificación del repositorio y el inicio de sesión en Azure usando las credenciales proporcionadas. Luego construye la imagen Docker, la etiqueta con el SHA del commit para trazabilidad, y empuja esta imagen a un **Registro de Contenedor de Azure (ACR)**. Esto asegura que cada cambio en el repositorio dispare una nueva imagen inmutable que puede ser desplegada. Finalmente, la imagen se despliega como una **Instancia de Contenedor de Azure (ACI)**, con especificaciones para CPU, memoria y variables de entorno, asegurando que la aplicación esté disponible y sea escalable en la nube. Este proceso se explica gráficamente en la siguiente imagen: 

![image](https://github.com/LuisPeMoraRod/SOA-Project1/assets/56405004/0617c4df-4bfe-4f5f-b00b-7c89ac1f013d)

La decisión de utilizar los recursos de Azure para alojar la aplicación se justifica a partir de la conveniencia de que el equipo de desarrollo contaba con un crédito de 200$ debido a la subscripción institucional del Instituto Tecnológico de Costa Rica. Por lo que se consideró esto como una ventaja grande sobre otras plataformas con las que no se contaba con este beneficio.