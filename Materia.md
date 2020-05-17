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

// clase a la que falté.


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

![](data:image/png;base64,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)


