# Programación Orientada a Objetos en Python.
Como sabemos la programación orientada a objetos es un paradigma de programación que se enfoca en simular las relaciones entre objetos tal como  es en la realidad, pero aplicado a un lenguaje de programación.

En este primer bimestre hemos aprendido las bases de este paradigma de programación en el lenguaje Java, por ende en esta wiki se explicará como se desarrollan estos conceptos en el lenguaje Python.

## Clases
Las clases son las plantillas para crear objetos, estas engloban los atributos y metodos que le darán las características propias al objeto.

En java las clases se definen usando la palabra reservada "public", junto a la palabra reservada "class", seguido del nombre de la clase con su primera letra en mayúscula, y por último el uso de llaves para englobar  los atributos y métodos de la misma.

Para definir una clase en Python se hace uso de la palabra reservada "class",  seguida de un espacio y el nombre comenzando por mayúscula de la clase,continuado con el símnolo ":" que se usa para iniciar el conjunto de atributos y métodos que se usarán en la clase a partir de la identación.

### Java

![Captura de pantalla 2022-06-10 135022](https://user-images.githubusercontent.com/92813866/173131338-4696b3fc-01dd-4d71-82f0-8cced8f99014.png)

### Python

![](https://github.com/valeriayunga/ejercicios_dia_uml/blob/main/image.png)


## Atributos (clase e instancia)
Las variables de instancia son declaradas dentro de la clase, pero fuera de cualquier función, se pueden utilizar desde cualquier método de la clase, se puede utilizar la palabra reservada this en el caso de java o de la palabra self en el caso de Python para acceder a ellas, pero al inicializarlas estas toman el valor de uno de los parámetros en el constructor.

Las variables de  clase son declaradas dentro de la clase, pero fuera de cualquier función, se pueden utilizar desde cualquier método de la clase, se puede utilizar el  nombre del atributo en el caso de java o de la palabra self dentro de los métodos en el caso de python para acceder a ellas, su diferencia con las clases de instancia es que no se inicializan con un parámetro del constructor, sino que pueden ser inicializadas tanto fuera como dentro de cualquier método.

### Java

![Captura de pantalla 2022-06-10 135126](https://user-images.githubusercontent.com/92813866/173131441-bfd08ede-9394-49cb-b48e-8319827d2700.png)

### Python
![Captura de pantalla 2022-06-10 105027](https://user-images.githubusercontent.com/92813866/173103875-61f62ac3-c8a5-4a4f-87cf-d8104b8816be.png)

## Métodos get y set
Como ya sabemos el método "set" establece un valor a un atributo, en Java se lo crea como un método público que no retorna valor seguido del  nombre del método el cual debe iniciar con la palabra "get" junto al nombre de la variable a la que se desea establecer un valor, continuando con unos paréntesis que contendría la variable cuyo valor se le asignaría al atributo deseado y unas llaves en donde se hace uso de la palabra reservada "this" para acceder al atributo y establecer su valor.

Con el método get se obtiene el valor de un atributo ya que retorna el mismo usando la palabra reservada "this".
En Python existen algunas maneras de definir los métodos set y get:
1. Se pueden usar métodos normales con las propiedades características de cada uno.
2. Usando la función property()que es una función incorporada que crea y devuelve un objeto de propiedad.
3. Usando decorador `@property`

### Java 
![Captura de pantalla 2022-06-10 135620](https://user-images.githubusercontent.com/92813866/173132143-c21a64ec-45e9-4f4d-bebb-0cbdcc518ffc.png)

### Python
![Captura de pantalla 2022-06-10 105000](https://user-images.githubusercontent.com/92813866/173104122-5234a14b-ecdc-4a48-bdaa-051459bbff65.png)
## Modificadores de acceso (public, protected, private).
Mientras que en Java los modificadores de acceso son palabras clave (public,private,protected) que especifican la accesibilidad de los atributos o métodos, en Python los miembros de la clase son públicos por defecto, se hace uso del símbolo "_" para indicar que el miembro es protegido, y se usa doble guión bajo para indicar que el miembro es privado.

### Java
![Captura de pantalla 2022-06-10 140324](https://user-images.githubusercontent.com/92813866/173133154-41167476-3e2c-4385-8e87-c60b2371d0d0.png)
### Python
![Captura de pantalla 2022-06-10 105033](https://user-images.githubusercontent.com/92813866/173104291-cc0b33f0-f6e5-4a98-8280-aaaa47a82a11.png)

_Morado --> protegido    
Verde ---> privado     
Amarillo--->público_    
## Constructores.
El constructor se utiliza para inicializar los atributos que deseemos de la clase.En java este método es público y lleva el mismo nombre de la clase.
En Python el constructor es una función que se declara con la palabra reservada "def" el nombre de la función constructora propia de Python `"__init__()" `
### Java
![Captura de pantalla 2022-06-10 141427](https://user-images.githubusercontent.com/92813866/173134861-49b26560-d728-43c0-b29d-380cba8d9ca8.png)

### Python
![Captura de pantalla 2022-06-10 105047](https://user-images.githubusercontent.com/92813866/173104444-f19d59a4-807d-4a3e-bd02-21617f685fec.png)
## Sobrecarga de constructores. 
La sobrecarga de constructores se refiere a tener varios contructores con diferentes parámetros, en Python se puede implimentar este concepto declarando múltiples condiciones, y usar un conjunto diferente de argumentos por cada condición.
### Java
![Captura de pantalla 2022-06-10 141242](https://user-images.githubusercontent.com/92813866/173134525-7dc46e4c-3b21-472c-95b1-8f91e77757ee.png)

### Python
![Captura de pantalla 2022-06-10 105039](https://user-images.githubusercontent.com/92813866/173104701-efd7202c-9c55-4518-bb44-b172c2fc3b44.png)
## Creación de objetos.
En Java se crean objetos en una clase "main", creando una variable de tipo de dato del objeto, seguido del "=" y la palabra reservada "new", 
En Python se pueden crear objetos en una clase "main", que se define como` "if__name__='__main__':"` a la que se le importa la clase del objeto de la siguiente manera "from Objeto import Objeto", para crear el objeto se define el nombre del objeto junto con el simbolo "=" y se usa el nombre de la clase añadiendole unos paréntesis donde se enviarán los parámetros del constructor para que se inicializen los atributos de instancia.
### Java
![Captura de pantalla 2022-06-10 141619](https://user-images.githubusercontent.com/92813866/173135039-baea558a-5a8c-4d18-b66e-7948fbd8db92.png)

### Python
![Captura de pantalla 2022-06-10 105103](https://user-images.githubusercontent.com/92813866/173104872-3bd7319c-c991-44a9-a4c4-aebc1e1fa65a.png)
## Validación de datos.
La validación de datos es el proceso de revisión de datos de atributos para comprobar si estos cumplen con las condiciones que requiere nuestro programa, en este proceso generalmente se usan métodos que retornen un dato boleano para confirmar si los valores entran en las normativas de nuestro programa, estos métodos también pueden retornar una excepción que nos especifique como nuestros valores no cumplen con las condiciones.
En Python se puede implementar este concepto definiendo un metodo que evalúe si los parámetros que se le han enviado son correctos usando un condicional que retorne `True` si es verdadero o una excepción si es falso.
### Java
![Captura de pantalla 2022-06-10 141708](https://user-images.githubusercontent.com/92813866/173135118-0adb5b30-46a6-4059-aed0-5d77c1ab9b5b.png)

### Python
![Captura de pantalla 2022-06-10 105053](https://user-images.githubusercontent.com/92813866/173104976-dc5c7fc0-77dc-4fa6-952a-d5f86243d517.png)

