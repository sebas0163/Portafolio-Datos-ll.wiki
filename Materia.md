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

