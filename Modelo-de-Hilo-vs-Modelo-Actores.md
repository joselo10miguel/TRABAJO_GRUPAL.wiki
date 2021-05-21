# Modelo de Actores 
Es un modelo conceptual de comunicación concurrente basado en lo que se llaman “actores”. ¿Y qué es un “actor”? Se refiere a un proceso de computación o a una función explícita.

***
Básicamente tú le envías a un actor instrucciones y este te devuelve información a ti.
Aunque en principio no parezca nada nuevo, ni revolucionario voy a explicar el funcionamiento de estos llamados actores para que lo entiendas mejor.
Un actor es un proceso computacional con una dirección. Esta dirección es como si tu le enviaras un mensaje al Actor. Es el equivalente a una dirección de correo. Como en el correo, los actores pueden tener diferentes direcciones o una sola dirección. Tu también le puedes asignar una sola dirección a múltiples actores. De esta manera es como puedes escalar tu aplicación para que pueda cumplir los requisitos de tráfico si un actor no es suficiente.
Principales características de los actores:
#### – Toda la computación es efectuada dentro del actor
#### – Los actores solo pueden comunicarse por mensajes
#### – En respuesta a un mensaje recibido un actor puede:
#### – Cambiar su estado o comportamiento
#### – Crear un número infinito de actores hijos
#### – Enviar mensajes a otros actores
Los mensajes son la columna de la comunicación en el Actor Model, ya que nos permitirán comunicarnos entre los actores.
Para poder comunicarnos con otros actores, cada actor recibe una dirección. Esa dirección solo podrá ser utilizada para enviar mensajes al actor, no para cambiar su estado.
Estos mensajes que se envían entre actores son inmutables, y son almacenados en una ‘mailbox’ que existe dentro de las direcciones de los actores.
Los mensajes son enviados al mailbox del actor y procesados en orden FIFO, un actor solo puede procesar un mensaje a la vez. Los actores están disociados, trabajan de manera asíncrona y no necesitan esperar a una respuesta de otro actor.
## El funcionamiento del sistema de Actor Model
Un Actor es una entidad de computación concurrente, independiente que responde a los mensajes.
Primero tenemos que entender el rol que hace el actor en el esquema general del Actor Model. Los programas concurrentes están divididos en entities que trabajan en subtareas distintas. Cada Actor hace su cuota de trabajo (subtarea) y cuando todos los actores han acabado sus tareas individuales, la tarea principal se da por finalizada.
# Hilos 
Una thread es un único flujo de control dentro de un programa. Algunas veces es llamado contexto de ejecución porque cada thread debe tener sus propios recursos, como el program counter y el stack de ejecución, como el contexto de ejecución. Sin embargo, toda thread en un programa aún comparte muchos recursos, tales como espacio de memoria  y archivos abiertos. Threads también son llamadas procesos livianos (lightweight process).
## Creación y ejecución de Threads
Hay dos formas de hacer una tarea correr concurrentemente con otra: crear una nueva clase como subclase de la clase Thread o declarar una clase e implementar la interfaz Runnable.
## Uso de Subclase
Cuando se crea una subclase de Thread, la subclase debería definir su propio método run() para sobre montar el método run() de la  clase Thread. La tarea concurrente es desarrollada en este método run().
## Ejecución del método run()
Una instancia de la subclase es creada con new, luego llamamos al método start() de la thread para hacer que la máquina virtual Java ejecute el método run(). Ojo para iniciar la concurrencia invocamos a start(), así invocamos a run() en forma indirecta. Si invocamos a run() directamente, se comportará como el llamado a cualquier método llamado dentro de un mismo hilo (sin crear uno independiente).
## Implementación de la Interfaz Runnable
La interfaz Runnable requiere que sólo un método sea implementado, el método run(). Primero creamos una instancia de esta clase con new, luego creamos una instancia de Thread con otra sentencia new y usamos el objeto recién creado en el constructor. Finalmente, llamamos el método start() de la instancia de Thread para iniciar la tarea definida en el método run()


# Diferencia Entre Hilo y Actor 
Un hilo es una "secuencia de actividad", independiente de objetos específicos. Puede ejecutar código que pertenece a objetos arbitrarios.
Mientras que un actor trata sobre un objeto específico que "posee" su propia "secuencia de actividad". Pero tenga en cuenta que esta secuencia de actores no es necesariamente un hilo. ¡De lo contrario!
Mirando esto desde el lado de la implementación, se podría usar un hilo para manejar muchos objetos de actor.

### BIBLIOGRAFIA
* Tomado de: 
* http://profesores.elo.utfsm.cl/~agv/elo330/2s10/lectures/Java/threads/JavaThreads.html#:~:text=En%20Java%20un%20hilo%20es,algo%20similar%20a%20exec().
* https://www.infor.uva.es/~fdiaz/sd/doc/hilos
* https://www.genbeta.com/desarrollo/manejar-la-concurrencia-con-actores


