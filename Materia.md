[Explicación ](https://www.youtube.com/watch?v=S0uc0LGJu-M)
# Administración de la memoria
## Sistema Operativo
El sistema operativo es el encargado de administrar los recursos de una máquina.

Entre sus principales funciones se tiene que en su mayoría es software y asigna los recursos a los procesos que se van a ejecutar. También es el encargado del acceso al disco duro, por lo que coordina el acceso a aplicaciones simultaneas.
* Los procesadores pueden tener varios procesos simultáneamente.

El sistema operativo posee un API que ayuda a manejar recursos abstractos y tiene funciones que conectan con el hardware.

### Generalizando 
* Administra procesos.
* Administra memoria.
* Administra la entrada y salida de datos.

### Características de la administración de memoria.
* La administración de memoria se puede observar como un todo, es decir que solo un proceso la puede usar y se puede ver como el proceso de memoria virtual.
* La RAM es cara y prestigiosa, por lo que la memoria debe de administrar la memoria.
* Antes la memoria no tenia separación y todo tenia acceso a la memoria, por lo que no se podían ejecutar varios programas a la vez. Ante este problema se optó por la re-localización estática, pero no funcionó.
* Cada proceso tiene su espacio de memoria reservado.
* Re-localización dinámica: si el programa crece, busca espacio.
* Swapping for multiprogram:

Continuación
# Heap y Stack

La forma en la está organizada la memoria depende del lenguaje.

## Heap
El heap se administra por el programador, esto se hace mediante el Calloc y el Malloc (se asigna el tamaño de memoria que se desea reservar) -> free para liberar y realloc.

Se puede evitar el heap, pero la idea de c y c++ es interactuar con la memoria. Los tipos tiene tamaños asignado (ejemplo sizeof(int)), y el asterisco simboliza un puntero, ejemplo (int* num).

* El virtual machine de Java es híbrido, lo que lo hace portable, esto diferente de c y c++, ya que este se encarga de transformarlo a binario 

Siempre se debe de liberar memoria después de usarla, ya que si no se hace hay un hueco de memoria que se le llama memory leak. La memoria se debe compactar, para evitar tener la memoria fragmentada.

Si la memoria se encuentra fragmentada la reasignación que hace el sitema operativo es costosa.

### ¿Qué usar Heap o Stack?
* Heap: se usa para grandes bloques de memoria, cuando se desea mantener una variable por mucho tiempo, o cuando se desea que una estructura crezca dinámicamente, esto para tener mayor control. También permite usar variables a nivel global.
* Stack: se usa para variables de tipo conocido que no crecen constantemente, y solo se usen en un método.

### Ventajas y desventajas del Heap
* Ventajas: más control en la memoria. 
* Desventajas: más bugs y más trabajos.
### Ventajas y desventajas del Stack
* Ventajas: usa solo copias locales, economiza tiempo y espacio temporal.
* Desventajas: solo existe en un cierto rango, no puede comunicarse con otra función.

# Punteros 
Apuntan a la memoria, son una referencia a la parte de la memoria donde se guarda la información.

//adjuntar ejemplo

Solo con ellos se puede manipular la memoria, en c. El nombre de la variable es el identificador de la posición de la memoria. Guarda una referencia.

El asterisco define la variable como un puntero, ejemplo:

int* numero;

Siempre se especifica a que tipo va a apuntar, para evitar errores y sea más fácil saber cuantos bytes leer luego.
Para asignar un valor de memoria se usa & y para obtener el valor se usa el *.

## Puntero Genérico o Puntero Void
El puntero void es una excepción a tener que asignarle un tipo a un puntero.

Ejemplo:

int data = 2;

void* ptr; 

int* int_ptr;

ptr = &data;
int_ptr = (int*)ptr; -----> esto es casteo.

En C no se hace casting solo se dice int_ptr = ptr;


Si coloco únicamente ptr lo que me devuelve es el espacio de memoria al que apunta, si coloco &ptr, me devuelve el espacio de memoria del puntero.

* Cuando dos punteros diferentes apuntan al mismo espacio de memoria se le denomina sharing.
### Deep Copy
Se hace una copia de lo apuntado en el puntero, ejemplo:

int* puntero2 = malloc (sizeof (int));
* puntero2 = *puntero.

Si se desea apuntar a un puntero se utiliza doble asterisco, ejemplo: 

int** pointer_p = &pointer;

Un puntero pesa 2 bytes 
* Paso por referencia: se pasa el puntero.
* paso por valor: se pasa el apuntado.

En C para asignar un puntero se usa malloc y para liberar se usa free, en c++ se usa new y delete.

Un bad pointer es aquel que existe pero no apunta a nada. 
### Vectores en punteros
Cuando se implementa un vector en un puntero, este apunta a la primera posición, de otra forma sería:

int* vec;
vec = (int*) malloc(sizeof (int)*3); -----> donde el tres es la cantidad de datos que se van a guardar.

Para hacer que un puntero apunte a otro puntero se establece de la siguiente manera:
 
** pointer_pointer = &ptr; -------> siendo ptr un puntero

Un puntero pesa dos bytes. Y en su declaración se le debe de asignar un valor.
* Se puede asignar un Nullptr o reservar el espacio con el operador new. Ejemplo : int* ptr = new int;
* Pointer sharing: se refiere a cuando dos punteros apuntan a la misma dirección de memoria.

El paso de parámetros por referencia se refiere a cuando se envía el puntero y el paso por valor cuando se envía el el apuntado.

Si se pasa por valor, se crea una copia del parámetro y se envía, pero si se envía por referencia, la variable si sufre modificaciones. 

En C para la asignación de un puntero se usa Malloc y para liberar se usa free, mientras que en c++ se usa new y delete. Esto se usa para evitar un badpointer.
* Bad Pointer: puntero que no apunta a nada.

# Little endian y Big endian.
Se refiere a cómo la información es guardada en memoria.

El little el byte menos significativo es el que obtiene la última posición de memoria.

El Big el menos significativo se guarda en la dirección más alta.

![](https://sites.google.com/site/arquitectura1500/_/rsrc/1479348961702/home/big-endian-vs-little-endian/%C3%ADndice.png)


# POO (Programación Orientada a Objetos)

### Objetos
* Un objeto es la instancia de una clase que empaqueta datos y funciones. 
* La interacción de un objeto se presenta cuando un objeto llama otro. 
* Los objetos son encapsulados, se puede decir que la forma de interactuar con un objeto es ,ediante sus métodos.

### Métodos
* La firma de un método es su encabezado.
* La interfaz de un método es el mismo método sin su implementación --------> int metodo(int num);
* El conjunto de métodos públicos son conocidos como la interfaz del objeto.


Cuando una instancia es creada, lo que pasa es que se le asigna memoria a un objeto.

### Herencia
* Su fin es reutilizar código.
* Una clase hijo solo puede tener un padre, pero esto se rompe en C++.
* Si se usa sobreescritura el método del hijo tiene más poder que el del padre.

### Clase Abstractas
* Define una interfaz en común para subclases.
* Sirven para implementar de diferentes formas los mismos métodos.
* No puede ser implementada, solo extendida.
* Puede tener métodos abstractos o concretos.

### Sobreescritura
* se define con la redefinición de un método del padre en el hijo.

### Sobrecarga
* Se refiere a la definición de  los mismos métodos en una clase, solo que difieren en parámetros.
* Se pueden sobrecargar operadores.

### Polimorfismo
* En general es tratar un objeto como otro.
* Permite a una clase sobreescribir un método del padre.
* Cuando se hace la solicitud de un método y la asociación del método y el objeto se hacen en el tiempo de ejecución se le llama polimorfismo dinámico.

Un objeto puede ser usado por composición o Herencia.
* Herencia: se define un objeto en términos de otro.
* Composición: se crea un objeto nuevo a partir de un la reutilización de otros objetos. Ejemplo: clase mano se compone de clase dedos y clase uñas.


### Cohesión y Acople
* Acoplamiento: es la interdependencia entre clases.
* Cohesión: es cuando hay muchos métodos en una sola clase, esto produce muchas llamadas dentro del objeto.
* Se busca tener un bajo acople y una alta cohesión. Sin embargo, los extremos son malos.
* Se busca un equilibrio.

![](https://github.com/sebas0163/Portafolio-Datos-ll/blob/master/ACOPLE.png)

* Se puede observar en el diagrama que A es acoplado a B e indirectamente a C.

### UML (UNIFIED MODELING LENGUAJE)
En un proyecto es necesario un balance entre planificación y codificación, por lo que se deben de buscar metodologías de desarrollo, administración de proyectos, buenas prácticas, frameworks y estándares y buenas herramientas.

Es una notación formal de ingenieros en computación. Es un lenguaje universal, cualquier informático lo puede entender.

Es creado por la unión de varias metodologías BOOCH, OOSE (oriented Object System Engineer), OMTE (object modeling tecnic), todo esto en el 96. Su fin es comunicar, visualizar, entender y controlar los riesgos. Posterior IBM compra UML.

La OMG lo define como estándar.

Modelar se considera una buena práctica. Prácticamente el UML es una abstraccion de la realidad.

Se compone de tres modelos:
* Funcional
* De objetos
* Dinámico
 
## Modelo Funcional 

### Diagrama de casos
* Unidad funcional coherente expresada en cambio de información.
* Se define como la interacción del sistema con diversos actores.
* Fragmenta el sistema en una serie de transacciones con sentido para el usuario.
* Posee una especificación de los datos, los cuales son el flujo detallado y el flujo alternativo.
![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/80/UML_diagrama_caso_de_uso.svg/1200px-UML_diagrama_caso_de_uso.svg.png)

* Se le deben de especificar como es la entrada de datos y los distintos flujos que puede tomar.

### Relaciones
* Asociación: asociación entre un actor y el caso de uso en el que participa.
* Extensión: es la inserción de datos adicionales en un caso base que no se conozca <<extend>>.
* Include: La inserción de un comportamiento adicional en un caso base base que la describe explicitamente. -------> << include >>
* Generalización: herencia.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9e/Notacion_Caso_de_Uso.svg/250px-Notacion_Caso_de_Uso.svg.png)


### Especificación
*Platilla de alto nivel.
* Posee varios flujos, uno básico o predeterminado y uno alternativo.

Generalización: Permite reemplazar el comportamiento del caso base. Es una relación más teórica

## Modelo de objetos

### Diagrama de clases
* Da un vista estática.
* Muestra la estructura del objeto (estructuras de datos, y operaciones).
* No posee información de comportamiento dinámico (es decir al tiempo de ejecución).

![](https://user.oc-static.com/upload/2018/01/26/15169802129988_Diagrama%20de%20Clase%20(3).png)

* En la representación del objeto los tipos de retorno y los tipos de los atributos se muestran así:

num : int
getNum() : int;


### Relaciones
* Asociación: conexión entre dos objetos.
* Dependencia: un elemento depende de otro, A depende de B.
* Generalización: herencia, apunta al padre y este puede ser abstracto.
* Realización: relación entre la especificación y su implementación (interfaces).
* Uso: relación en que cada elemento usa otro de otra clase para funcionar.
 
![](https://github.com/sebas0163/Portafolio-Datos-ll/blob/master/diagrama%20de%20objetos.png)

### Agregación y Composición
* Agregación: Los objetos que la conforman son diferentes, si se elimina el contenedor el contenido todavía existe.
* Composición: Si no hay contenedor el contenido no existe.

![](https://notenmathematik.files.wordpress.com/2010/05/figura7_11_thumb.png?w=144)

Ejemplo de realización (interacción con una interfaz):

![](https://github.com/sebas0163/Portafolio-Datos-ll/blob/master/realizacion.png)

### Diagrama de Componentes
Muestra todo lo relacionado a una acción en específica en un solo componente.

![](https://www.researchgate.net/profile/Luisa_Rincon4/publication/326583732/figure/fig4/AS:652028158152704@1532467035718/Figura-39-Diagrama-de-Componentes-Aplicacion-Tiempo-Laborado.png)

### Diagrama de Despliegue 

Básicamente es colocar donde van a estar físicamente los componentes.

![](https://diagramasuml.com/wp-content/uploads/2018/11/despliegue-1.png)

## Modelo Dinámico 
### Diagrama de secuencias
* Define como se realizan las llamadas de los métodos.
* Se incluyen las clases desde arriba.
* En síntesis muestra el proceso de ejecución de un programa (Comportamiento dinámico).

![](https://ingsotfwarekarlacevallos.files.wordpress.com/2015/07/81.png?w=640)

# Patrones de Diseño 
* Su funcionalidad es reutilizar código de soluciones, que en su momento fueron muy bien empleadas, en un proyecto.
* Como es una solución general, este se puede adaptar a un problema, pero no siempre puede ser utilizado.
* Son conocidos a nivel mundial, y son aprobados.
* No se deben de usar solo por usarlos.

Cada patrón está compuesto por los siguientes elementos:
* Nombre: describe el patrón.
* Problema: describe cuando usarlo y en bajo qué contexto.
* Solución: describe los elementos que pueden arreglar el problema.
* Consecuencias: evalúa los resultados de la implementación del patrón. Analiza los costos, beneficios y las alternativas.

Los patrones se clasifican por propósito y alcance.
* Propósito: Creacional(proceso de creación), estructural (Composición de los objetos y clases) y comportamiento (interacción entre clases y objetos).
* Alcance: Clases (interacción entre clases y subclases) u Objetos (interacción entre objetos y como estos cambian en el proceso de ejecución).

![](https://2.bp.blogspot.com/-JGFgyyxSvLY/UdtNkarILWI/AAAAAAAAACA/dlNQztnFmdY/s1600/1.png)

## Creacionales
Se encargan de la abstraer el proceso de instanciación. Permite crear un sistema independiente de creación, composición y representación de los objetos.

Encapsula el conocimiento de todas las clases u objetos que el sistema usa. También permite ocultar como las clases son creadas y puestas juntas.

### Builder
Separa la construcción de un objeto complejo de su representación, así un mismo constructor puede crear varias representaciones.


* **Estructura:**

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f3/Builder_UML_class_diagram.svg/800px-Builder_UML_class_diagram.svg.png)

* **Colaboraciones:**

![](https://mindwaresrl.com/wp-content/uploads/2015/12/secuencia-builder.png)

Donde el cliente es el que crea al director y se encarga de configurarlo para la creación y el director se encarga de la creación de todas las partes y devolver el producto.

* **¿Cuándo aplicar?**
1. Usar cuando el objeto tiene que ser independiente de las partes que lo componen y de como son creadas.
2. Cuando se necesitan diferentes representaciones del objeto.

* **Consecuencias**
Permite variar con la representación interna del producto, haciendo que no se pueda observar la estructura interna del producto, ocultando el proceso de ensamblado. Solo se necesita un nuevo constructor para la modificación interna de un producto.

Aísla el proceso de construcción del de representación mediante el ocultamiento del proceso de creación ya que el cliente no necesita saber más información sobre este proceso. Un director puede reutilizar diferentes constructores.

Permite más control del proceso de construcción.

## Estructurales
Se encargan de como las clases u objetos son compuestos. Describe la forma en como son compuestos los objetos y permiten crear nuevas funcionalidades.

### Facade (Fachada)

* **Propósito**
1. Se utiliza para unificar varias interfaces en una más simple.
2. Permite crear una interfaz de muy alto nivel que permite acceder de forma más fácil a las demás.

* **Estructura**
![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d4/Facade_UML_class_diagram.svg/1000px-Facade_UML_class_diagram.svg.png)

* **Colaboraciones**
1. El cliente se comunica con los subsistemas mediante el uso de la fachada, esta recibe los datos y los envía a los subsitemas correspondientes.
2. El cliente no tiene acceso a los subsistemas.

* **Ejemplo**
![](https://www.w3big.com/design-pattern/facade_pattern_uml_diagram.jpg) 

* **¿Cuándo aplicar?**
1. Cuando se desea tener una interfaz o entrada más simple a un sistema complejo
2. Cuando las interacciones de los clientes con las implementaciones son demasiadas y se desea "desacoplar" el sistema.
3. Cuando se desea esconder la complejidad de un sistema.

* **Consecuencias**
1. Acople bajo
2. Interfaz sencilla
3. No previene que los clientes accedan a las clases directamente.

### Adapter
* **Propósito**
1. Convierte una interfaz de una clase en una que el cliente espere.
2. Permite que dos clases que no son compatibles puedan trabajar juntas.

* **Estructura**

![](https://upload.wikimedia.org/wikipedia/commons/e/e5/W3sDesign_Adapter_Design_Pattern_UML.jpg)

* **Colaboraciones**
1. El cliente ejecuta las operaciones del adapter y el adapter ejecuta las del adaptee.

* **Ejemplo**

![](https://1.bp.blogspot.com/-BtyevRhJ8kQ/V8RcRgr9gSI/AAAAAAAAG5Y/Xqh86wVJvQgfMLC3XCs1RRP8HLFeFRCiwCLcB/w1200-h630-p-k-no-nu/adapter_design_pattern_in_java_example.png)

* **¿Cuándo Aplicar?**
1. Cuando se desea utilizar un clase existente pero su interfaz es incompatible.
2. Cuando se quiere reutilizar clases que cooperen juntas pero no son necesariamente compatibles.
3. Cuando se hay muchas subclases, pero no es práctico subclasificar todas. (Objetos unicamente).

* **Consecuencias (Clases)**
1. No funciona cuando se desea adaptar un clase y todas sus subclases.
2. Se sobrescriben algunas funcionalidades del adaptado.

* **Consecuencias (Objetos)**
1. Se pueden añadir funcionalidades a todos los adaptee.
2. Es difícil sobrescribir funcionalidades.

## Comportamiento 
Están relacionados con los algoritmos y la asignación de responsabilidades de estos. Se involucran en la comunicación e interacción de objetos y clases.

### Observer
* **Propósito**
1. Establece una relación una a muchos entre clases y objetos. Así si un objeto cambia todos los dependientes a este son notificados.

* **Estructura**
![](https://i.stack.imgur.com/TeMye.png)

* **Colaboraciones** 
1. El sujeto concreto notifica de cualquier cambio a sus observadores, esto para evitar que los estados de estos sean inconsistentes con el del sujeto concreto.
2. El observador concreto puede solicitar más información sobre el cambio.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/41/SecuenciaObservador.png/440px-SecuenciaObservador.png)

* **Ejemplo**

![](https://www.researchgate.net/profile/Michael_Perscheid/publication/224198176/figure/fig2/AS:667774309388288@1536221210042/Observer-pattern-running-example.png)

* **¿Cuándo aplicar?**
1. Cuando un objeto cambia su estado y desea notificar a todos los dependientes si saber quienes son.
2. Cuando hay una dependencia de A con B.

* **Consecuencias** 
1. Desacopla al sujeto de los observadores.
2. No se sabe de la presencia de los observadores ni el costo del cambio en todo el sistema.
3. Es difícil que los observadores sepan que cambió. 

// Cadena de responsabilidad.

# Calidad de Software
Se puede hablar de calidad en el proceso de creación de software y y calidad en el producto. El objetivo de la calidad de software es que el cliente reciba lo que espera.

* En el proceso: se espera que se sigan algunos lineamientos de la mejor forma y al menor costo. El proceso es vital.
* En el producto: se habla del tiempo de ejecución.

* QA (Quality Assurance): Es el control de aseguramiento. Conjunto  de actividades para asegurar que el proceso es el adecuado y que este cumpla con sus objetivos en el tiempo solictado. --------> proceso de construcción.
* QC(Quality Control): Es control de calidad. Es un conjunto de actividades diseñadas para evaluar o diseñar un producto. Se relaciona con la evaluación del producto.
* Testing: sirve para asegurar la calidad y sirve como una medida para controlar la calidad.

Son términos independientes.

Usar QA permite tener procesos optimizados de software de calidad. (Se administra la calidad)
Usar solo QC es hacer testing sin pensar en como solucionar los defectos del proceso.  (Se hacen pruebas de calidad de las salidas)
### Testing 
* Es una actividad del control de calidad, pero también debe de ser ejecutada en el proceso.
* También permite evaluar el producto en el proceso de desarrollo
* "QA engineers" es confundido con tester, porque suena mejor.

### ISO (International Standar Organization)
* Define la calidad como el grado de satisfacción de requerimientos funcionales y no funcionales que reúnen un conjunto de características de un producto
* Requerimientos: funcionales y no funcionales.
* Hay muchas especificaciones/ estándares formales para calidad de software.

### ISO/IEC 9126-1 Calidad de Software
* Es generalmente el estándar más aceptado.
* Su principal objetivo es editar los sesgos que tenemos los humanos que pueden afectar de forma adversa el desarrollo de software. Confirmation bias: es la acción de cuando un programador prueba su código y resulta que hace lo que espera ---> si yo prueba mi código voy a encontrar menos errores que cuando un externo lo haga.
* Se dividen en: modelo de calidad, métricas internas, métricas externas y calidad en uso de métricas. Se usan en el producto, no en el proceso, pero no implica que no sean importantes para.
* Modelos de calidad: define los atributos internos y externos.
* Métricas internas: relacionado a estructura, arquitectura del software. Como está compuesto, clases, relación entre ellas...
* Métricas externas: se relaciones con la forma de como se comporta el software bajo ciertas circunstancias.
* 

// continuar, video cortado 

// salto a la clase del viernes 15

# Análisis de algoritmos
Un algoritmo es una serie de pasos para resolver un problema 

## Algoritmos de Búsqueda
### Búsqueda secuencial
Es una búsqueda simple algorítmica. Es usada para la búsqueda en listas y vectores, Tiene un complejidad de O(n).

Siempre se asume que un array está ordenado.

### Búsqueda binaria
* Está basado en un árbol binario.
* Encuentra un array ordenado. 
* Divide el array  en dos y compara <, > o =.
* Si Array [i] = x termina. Si es menor se va hacia la izquierda y sino hacia la derecha.
* Tiene un comportamiento O(log(n)).
* Ejecuta el algoritmo con el subarray de la izquierda o derecha

// adjuntar ejemplo código y grafico.

### Busqueda interpolar
* Basado en búsqueda binaria
* En cada paso trata de adivinar en donde se encuentra el dato.
* Se basa en la idea de buscar a una persona en un directorio.
* Low es la pos 0 y high es el largo -1.
* Complejidad de O(n).
* El medio se calcula de la siguiente forma: (low + ((dato- array[low])*high)-low)/(array[high]-array[low]). Ahora se parte del medio.
* Ya con el medio calculado, el nuevo low va a ser dependiendo de si se trabaja con la parte derecha o izquierda del array, si es con la izquierda sigue igual, pero si es con la derecha sería el medio +1.
* El high se rige igual si, pero este cambia si se trabaja con la parte derecha, que sería el medio -1.
* Es más eficiente
### Hashing
* Se basa en el cálculo de los valores por una función.
* Se accede directamente, a partir del valor se puede acceder al índice.
* Se evalúa el valor en una función y este cacula un indice (x,y).
* Un indice (celda)puede tener varios valores (como una lista).-------> lista de listas.
* Mapea grandes datos en unos más pequeños.
* Es muy rápido.
* Cada celda se le llama bucket.
* Hashing simple es una función de identidad -----> no es muy usada ya que el calor es igual al indice.
* Las mejores funciones para el hashing son las biyectivas e inyectivas.
* Dato = valor = key.
* **Método de los números primos**: así el indice es el residuo de la división con este.
* **Método del cuadrado**: se toman "r" dígitos de los que están en medio y estos va a ser los indices. Esto valores estan entre 0 y (2^r)+1.
* **Método del truncado**: se ignora parte del dato y se usa el resto. No siempre son sucesivos.
* **Folding**: divide el dato en partes y combina estas parte con aritmética (+,-,*,/).
* Se puede definir cualquier función que se desee. 
* **Problemas**: colisiones, dos o más valores pueden manejar varios indices (no hay problema si se usa la estructura adecuada, pero es un poco más lenta la búsqueda), es muy difícil evitarla. Y también afecta una mala elección de la función.
* **Problema 2** es que un indice está vacío y otro está muy lleno, lo cual es muy difícil de buscar. --------> se pueden combinar algoritmos con estructuras.
* **Problema 3**: tablas de hash pequeñas y con muchos valores por ser ordenados. Puede ser ventaja y desventaja. ------> la idea del hash es acceder de forma directa. 
* Las colisiones son muy costosas.
* **Lidiar con las colisiones**: 
// adjuntar ejemplos de cada función

## Pathfinding
* Busca la ruta más corta (en tiempo o costo) entre dos datos entre dos datos.
* Basado en el algoritmo de Dijkstra.
* Se usa para resolver laberintos.
* Explora sus nodos adyacentes y calcular el más cercano, así se exploran los adyacentes, se logra conocer varia información y se calcula la ruta más corta.
* Es un algoritmo que se ejecuta sobre una matriz.
* Este tipo de algoritmos se ejecuta en juegos de estrategia
* **La forma más simple**: 
* **Random bouncing**: hay obstáculos, se toma el camino más fácil aleatoriamente, es sencillo, pero puede ser costos.
* Object Tracing: si usted sigue el muro a la derecha o a la ziquierda, este se sigue. Básicamente es ir directamente a la meta y cuando se encuentre un muro se va "pegado" a la pared, evada el obstaculo hasta que se pueda llegar a la méta.

// añadir ejemplos del juego

## Bread-firsth Search:
* Basado en grafos de búsqueda.
* Se usa cola para esta búsqueda.
* El primero en amplitud es el más a la izquierda. ----> con cola.
* El primero en profundidad es el hijo más a la izquierda. ------> con pila.
* Si hay un camino a la meta, este lo encuentra.
* Es inefeciente y los movimientos diagonales son costosos.
// ver los pasos.

### Distnace-First Search

// ver diapositivas 

## La mejor heuristica
* Basado en la distancia más cercana al objetivos.

### A* (PathFinding)
* Preciso
* Rápido
* Uno de los más utilizados en programación de juegos
* Es extremadamente configurable a un particular tipo de juego y mapeo. ------> flexible

// agregar imagen
* Divide el área en otro tipos de figuras.
* El punto céntrico en cada cuadrado es llamado nodo.
* Fórmula F= G+H. -------> G es el costo de moverse de un punto al final, H (Heuristica)costo de moverse de un cuadrado a otro.
* Se tienen dos listas, una abierta (nodos vecinos) y una cerrada (nodos visitados).
* Dos fórmulas Manhattan y  // investigar fórmulas.
* Se usa Manhattan para calcular los valores de H para todos los nodos
* Se calcula H como 1 por cada cruce de fronteras hasta llegar a la meta.
* G se debe de definir un una formula constante.
* El costo del movimiento diagonal se calcula con pitágoras.
* Cada nodo tiene padres, a la lista abierta se añaden todos los nodos del alrededor. Y en la cerrado donde se está.
* F se le suma G + H, entonces se sacan los valores de F para cada nodo.
* Se selecciona el valor más bajo de F, si coinciden en F, se elije el nodo que sigue y se añade al los visitados y se eliminan de los vecinos.
* Los Bloques en los que no se puede caminar no se agregan a las listas.
* Hay excepciones con los costos (investigar bien)
// Más claro con el video min 50 lo explica más claro y ejemplo de la clase 1 de la semana 8.

* **Es un algoritmo de inteligencia artificial.**

### Datos del video del algoritmo A*
* El h puede pasar por los cuadros rojos.

* Para calcular la ruta final se calcula la H con la F.


# Diseño de Algoritmos 
Un diseño es un plan o un dibujo producido para mostrar la apariencia y funciones de un objeto, antes de construirlo. Se debe conocer el propósito, la planificación o la intención detrás de un producto.
Es un proceso que consta de varios pasos:
* Formular el problema con mucha precisión matemática.
* Diseñar un algoritmo para el problema, se pude reutilizar otros algoritmos. 
* Analizar el algoritmo para confirmar que es el correcto y evaluar su eficiencia.

* hay diferentes formas para evaluar la complejidad inherente de un problema y formular el algoritmo que lo va al resolver.
* Todas las técnicas de diseño se vuelven familiares.
* Con experiencia es posible catalogar los problemas en categorías.

Técnicas para diseñar
* Divide y vencerás
* Backtracking
* Programación dinámica
* Algoritmos de heuristica (genéticos y greedy)
* Algoritmos probabilisticos.

## Divide y vencerás 
* Divide el problema en partes pequeñas
* Conquistar resuelve los problemas en cada parte de manera iterativa
* Combina las soluciones en una grande.
* Una vez no se pueda hacer el problema más pequeño, eso quiere decir que estamos en el caso base.
* independientes subproblemas
* Es recursivo 
* Es muy eficiente
* Puede ser naturalmente paralelizado

### Ventajas
Es limpio, elegante, robusto, fácil de debuguear

### Desventajas 
Toma más tiempo de ejecución que las iterativas y tiene una complejidad asociada al stack

Ejemplo: Búsqueda binaria y mergesort, quicksort, strassen (multiplicar matrices), Karatsuba (multiplica dos numero grandes, dividiéndolos en  números pequeños y luego trabajándolos).

## Backtraking 
Propuesto por Henry Lehmer. Trata de regresar en los pasos en caso de que no se puede avanzar.
* Es una ruta metódica para tratar varias secuencias de decisiones hasta que funciones.
* Se puede ver las posibles soluciones como un árbol.
* El problema consiste en pasos (nodos) y acciones (direcciones que guían a nuevos estados).
* Si un nodo 
* Elimina posibilidades para encontrar nuevas soluciones.
* Encuentra todas o algunas posibles soluciones
* El backtracking natural es recursivo
* Prolog usa mucho este algoritmo.

[N reinas](https://www.youtube.com/watch?v=XQYGwKiqV3Y)

## Programación dinámica 
Richard Bellman fue el creador en el 50.
Difiere del divide y vencerás.
* Busca una estructura ocken.
* Busca optimizar la solución con la combinación de soluciones optimas.
* El espacio de subproblemas es pequeño, por lo que se tiene que resolver el mismo subproblema una y otra vez.

## Algoritmos Heurísticos
* Son algoritmos que buscan soluciones que están muy cerca de la optima
* Algunos escenarios con buena precisión sacrifican el desarrollo

### Greedy Algorithms

Son algoritmos voraces, sigue un pasos sistemáticos para resolver el problema, es similar al divide y vencerás. Busca una solución a partir de problemas pequeños.

En el Greedy normal se parte del más grande, diferente de la programación dinámica, que se parte del más pequeño. Los items tienen que estar ordenados.

Se empieza de menor a mayor. Se juntan las mini-soluciones y al hacerlo se tiene una solución general.

Construye una solución en pequeños pasos, escogiendo que hacer en cada paso. Siempre pensando lo mejor que se puede escoger en el momento. Tiene varias funciones (investigar).

Es relativamente rápido, la solución optima depende de la heuristica, muchas veces no la encuentra 
### Algoritmo de la Mochila 
* Se tiene una mochila y se puede cargar con un peso definido, pero los productos con los que se cargan tiene "precio".
* El objetivo es llenarla lo máximo posible con las "cosas" de más valor.
* Es un problema de optimización 
* Puede ser minimizar el peso ganando lo máximo posible.
* Puede realizarse fraccionado (Se puede optimizar todavía más porque se puede elegir partes de algo) o con elementos completos (únicamente el elemento total).
* En el fraccionado se averigua el valor del objeto individual y se elije el de mayor costo ----> depende del enfoque (peso o costo) y es incremental.
* Va en orden de mayor costo al menor, en caso del enfoque con costo. 
* Cuando ya no entra más se fracciona.
* Se siguen dos condiciones, tomar x  o no tomar x, donde x es cada elemento.
* En caso de elementos completos, se hace uso de la conveniencia, donde se eligen los elementos que cumplan mejor con el peso de la mochila.
* No se puede regresar porque no es backtracking


### Algoritmo de la mochila por fuerza bruta
* Se consideran todas las soluciones posibles 
* Es costoso
* Se puede resolver usando un árbol, donde se tienen dos estados, elegir o no elegir, al tener dos estados se usa un árbol binario.
* Por lo que se tiene base 2 a la 3 items = 2^3, por lo que se tiene que en el nivel más bajo hay 8 hojas. Es exponencial.
* Donde del nodo (item) se toman dos rutas, se elije o no (0,1).
* La idea no es esta.
* **Nota:** con el backtracking se encarga de irse devolviendo y "podando el árbol", trata de mejorarlo, pero tiene que ir por todas las rutas. ----> es una fuerza bruta

[Video Mochila](https://www.youtube.com/watch?v=fVrPwSkSo0I)

[Código Mochila]( https://www.geeksforgeeks.org/0-1-knapsack-problem-dp-10/)

### Explicación del código de la mochila
* Dos for, el primero de 1 a n =====> n = filas. El segundo de 0 a c =====> c = columnas.
* Ver el video de la clase, mejor explicado min 38
* se elije lo que cambió con la casilla de arriba

### Algoritmo de Dijkstra
* Partiendo de la posición de donde está busca una solución, no explora todo el espacio 
* Elije la mejor solución inmediata, no la global.


### Algoritmos Genéticos
 
* Están inspirados en los procesos evolutivos.
* En los 50 se investigan los procesos evolutivos para desarrollar tecnología (seleccion natural, herencia genética y mutaciones)
* Charles Darwin, holland
* Es adaptativa por sus iteraciones, son x iteraciones para poder llegar a la soluciones optimas.
* Es un algoritmo de exploración inteligente y búsqueda aleatoria usada para resolver problemas de optimización.
* No es completamente aleatorio, porque haca uso de la información histórica, esto estimula el proceso de selección natural.
* En un programa el cliente no ejecuta el algoritmo, sino que se  incorpora  la solución de este en la aplicación del cliente.



Tiene que tener definida la representación genética de la solución dominante y el fitness que evalúa en la función la solución dominante
* Célula: contiene los cromosomas 
* Cromosoma: toda la fina de una matriz
* Genotipo: características de una célula
* Trait: aspecto de un individuo 
* tiene que estar definido la representación genética de la solución dominante
* Reproducción: combinación de genes.
* Mutaciones: cambios o errores durante la reproducción 
* Fitness: elige al mejor individual, cuantas veces se puede reproducir antes de morir.
* Individual: cualquier posible solución.
* Población: grupo de todos los individuos 
* Genoma: coleccion de lo cromosomas de todos los individuos 
* Espacio de búsqueda: todas las posibles soluciones para un problema

*Generalmente se define como un array de bits de longitud fija  donde un cero es la ausencia de una característica y un 1 la presencia.
* Trata de arreglar el largo de la representación
*No desperdicia espacio 
* Un cruce puede tener diferentes formas de hacerlos
* Mutación es variar los bits
* Inversión es mover bits o cambiar.

### Pasos para la creación del algoritmo genético y como funciona 
**Pasos**
* Se define el código de la solución
* Se define los pramaetros del algoritmo
* Se crea la población inicial.
* Se mide el fitness de los individuao para escoger a los mejores
* Se seleccionan los padres
* Se reproducen los padres
* Se crea una nueva población
* Se vuelve a medir el fitness

**Como funciona**

Con el algoritmo de la mochila. 
* **Paso 1:**
* Se define un numero de aleatorio para hacer las las filas (población de cromosomas) de características, es decir las combinaciones, todo con 1 y 0.
* La combinación puede exceder la capacidad de la mochila. 
* Ejemplo: the quick brown fox jum over the lazy dog.
* **Paso 2:**
* Se establece el tamaño de un gen, la taza de mutación, el método de mutación, el método de selección, la condición de parada...
* **Paso 3:**
* Se genera la población y se hacen mezclas 

* **Paso 4:**
* Con el peso y el valor de cada gen se determina el máximo valor con el máximo peso que puede tener la "mochila"
* Se eligen los que valgan más, según porcentaje definido.

* **Paso 5:**
* Se seleccionan los padres con base a su fitness, pero también se seleccionan otros métodos. 
* Se puede hacer una ruleta, donde se le asigna un espacio a cada padre de acuerdo a su fitness.
* Los fitness más grandes le dan mayor espacio en la ruleta al individuo.
* Steady state: remplaza los individuos más débiles por los nuevos descendientes, esto por porcentajes 
* Se puede definir como uno quiere la selección de los individuos

* **Paso 6:**
* Se puede usar crossover, que es seleccionar los algunos genes y unirlos con los del otro padre.
 // adjuntar tipos de cruce (uniforme , two halfs, half)

* Antes durante o después del cruce se pueden cambiar los individuos.

* ** Paso 8:**
* Se verifica si hay un individuo que soluciones el problema, en caso de que no se vuelve a hacer un cruce.
* Se puede parar el algoritmo después de tantas iteraciones.

[Video  Mochila gene](https://www.youtube.com/watch?v=86DaXndBVI4)

### Aplicaciones de los Algoritmos Genéticos
* Para problemas de clasificación  (no reconoce patrones)
* Se usan para reconocer espacios
* Busca la mejor combinación de parámetros para resolver un problema
* Optimizaciones, medicina, economía, crear redes neuronales, paralelizan, procesamiento de imágenes, programación de horarios...
* Especifica: usarlos para crear programas ----> programación genética. Es diferente a algoritmos genéticos ya que la primera es una aplicación de estos.
* Diferentes paradigmas: arboles, grafos, evolución gramatical

### Algoritmos Probabilísticos 
* Usa números aleatorios para decidir que hacer 
* El comportamiento puede variar en cada ejecución
* **Probabilítico vs Determinístico**
 * **Probabilístico:** puede encontrar diferentes soluciones, pero no puede ser certera la solución, la probabilidad es muy bajo

Incluso si el algoritmo es determinístico la solución no es 100% precisa, esto por que se produce un aproximada solución, el hardware falla.

### Categorías del algoritmo probabilístico 

* Las Vegas: siempre encuentra el resultado correcto, y sino manda un error
* Monte carlo: producen resultados correctos con alguna probabilidad, puede enviar un resultado que no sea correcto  

* Ejemplo: Hasing, sorting, searching, load balancing, arboles de expansión mínima , shortest path.

## Geek Corner 
La diferencia entre una pagina web y una aplicación web es que la pagina muestra información, mientras la aplicación permite ejecutar acciones. La app  tiene una base de datos y sus componentes son: interfaz(cliente), servidor(lógica), base da datos, comunicación

Varias arquitectura: cliente-servidor, procesamiento distribuido.

### **¿Qué es Ajax?**
Es JavaScript y XML asíncrono, donde busca presentar información de la manera más rápida. No espera a que una instrucción se cumpla, continua.

Permite que el cliente pueda seguir con su actividad en lo que se procesa su respuesta.

### ¿Web Server, tooljkits, frameWorks, Web aplication server  ?
* Toolkits: herramientas o colección de bibliotecas que contiene un conjunto de elementos.
* FrameWorks: contenedores para trabajar
* Web Server: servidor donde se puede alojar contenido web (css, html,xml...), aloja contenido html y lo ejecuta el cliente como http, paginas estáticas.
* Aplication server: orientado al desarrollo de aplicaciones, se enfoca a alojar código que se puede ejecutar en diferentes lenguajes. 


Una pagina web es una pagina que puede ser accesada por medio del world wide web. Una pagina web puede ser escrita en JS, html, XMl. El navegador lo parsea y lo muestra.

El contenido estático es aquel que no está conectado a base de datos y los elementos son muy básicos. Las paginas dinámicas pueden cambiar el contenido mediante lógica y el servidor no por el cliente.


Una aplicación web es un software que corre en un browser.

Para correr un aplicación se necesitan un browser un bd service aplicatio server y web server.

// adjuntar diagrama 

* Backend: procesamiento de datos, lado del servidor
* Frontend: lo que se le muestra al cliente 

# Algoritmos de Compresión

* **Tipos de compresión:** lossless compression (reduce las redundancias, pero no se pierde información), lossy compression (elimina información innecesaria), arithmetic coding (codifica todo el mensaje en un número simple).

* **Nota:** Cuando se digitaliza algunos datos se pierde información.

La compresión no siempre es recomendable, en un video si se acepta cierta compresión y en una llamada, depende del contexto. 

## Lossy Compresion 
* Se pierde información
* La secuencia original no puede ser regenerada de la secuencia comprimida.
* Puede usar compresiones inexactas para representar el contenido, pero una buena compresión llega a pasar desapercibida.
* Es la más utilizada para archivos de audio, video e imágenes, en especial en medios de streaming (se pierde un poco la calidad del dato).

## Lossless Compression

* Se reducen los bit identificando y eliminadno redundancias
* Algoritmos: huffman code, LZ77, LZ78, LZW


## Código de Huffman
* Su idea es asignar códigos binarios lo más cortos posibles a los símbolos que ocurren con más frecuencia 
* Aplicaciones: jpg, png
* Ver pasos en el video.

[Video Algoritmo de Huffman](https://www.youtube.com/watch?v=m5yHxjds3_Y)


* Los códigos se guardan para que el descompresor pueda reconstruir los datos.
* Los bits viene seguidos.
* Cuando el proceso alcanza una hoja el descompresor encuentra el valor original y devuelve el valor del símbolo, posterior se devuelve a la hoja
* La cantidad de nodos por crear son 2*(n-1) con n el numero de letras y nodos padre son (2*n)-(2)

## Algoritmo LZ77
* Basado en ventana corrediza. 
* Desarrolado por Lempel y Ziv en 1977 también  fue llamado LZ1.
* Se tiene el texto y este va netrando en una ventana.
* La ventana tienen dos partes el buffer y la parte analítica del texto.
* Busca patrones o repeticiones.
* Se asigna un tamaño al buff de búsqueda, al buff de datos y a la ventana (buff búsqueda + buff datos).
* Se toma la primera letra del buff de datos y busca en el buff de búsqueda si aparece, sino está se añade una tupla al buff para indicar la cantidad de repeticiones y la distancia.
* El offset es cuantos elementos de distancia está una repetición de otra.
* Si el elemento se encuentra en el buff de búsqueda se añade una repetición en la búsqueda e inmediatamente se añade al buff de búsqueda el elemento siguiente esto sino coincide la repetición con el buff de datos.
* La tripleta marca la pos de la aparición, las casillas en que se desplaza tomando datos y finalmente el carácter que sigue.
* Se realiza una comparación con el carácter que sigue y si coinciden se va tomando el patrón en posiciones. 

## Algoritmo LZ78 
* Se inicia con output vacío  y el index en 0.
* Se va aumentando el index según la entrada de datos.
* Va consultando si se encuentra cierta concatenación en las revisiones anteriores 
* Fue desarrollado en 78, también llamado LZ2.
* No se compone de la ventana y está compuesto por un diccionario segun el patron de las apariciones.
* El árbol se va construyendo según las concatenaciones.

## Algoritmo LZW 
* Se toma el diccionario con sus valores, que es su posición .
* Se van  buscando subcadenas y se van juntando.
* Se pueden generar valores que extra que no se usan. 

[Video Algoritmo LZW](https://www.youtube.com/watch?v=rZ-JRCPv_O8)

## Codificación Aritmética 
Algoritmo común que se usa en los tipos de compresiones.
* Hace uso de probabilidades 
* Los símbolos que aparecen más tienen menos bits que los que aparecen menos.
* La división del intervalo está basada en porcentajes según la aparición del símbolo 
### Ventajas
* Convierte la cadena en una entrada de punto flotante con un rango de  0 a 1. 
* El punto inicial es en 0 y el final en 1. 
* El intervalo es dividido en subintervalos. 
* Cada intervalo corresponde a un símbolo. 

### Fórmulas para los límites del algoritmo
* **Superiores:**   AI +(AS-AI)*NS
* **Inferiores:**   AI +(AS-AI)*NI
* Con AI como antiguo inferior, AS antiguo superior, NI nuevo inferior y NS nuevo superior. 

[Video codificación aritmética ](https://www.youtube.com/watch?v=0HrshNMph60)

# Base de Datos
Permite el almacenamiento de datos. Se dividen en varias (Centralizadas, Distribuidas, Personales, End-User, comerciales, opcionales, rotacional, nube, de grafos, Orientada a a objetos)

Las filas son llamadas **registros** y las columnas **campos**

### Operaciones comunes
* Leer registros, crear registros, borrar y actualizar (CRUD)
* SQL structure query lenguage 
* Insert, delete, select, update.







