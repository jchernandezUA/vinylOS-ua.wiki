## Dispositivos de prueba

### Teléfono 1

OnePlus 10 Pro 
RAM:
12 GB de RAM LPDDR5.

Almacenamiento interno:
Variantes de 128 GB
Tecnología UFS 3.1 para velocidades de lectura y escritura rápidas.

Procesador
Chipset:
Qualcomm Snapdragon 8 Gen 1
GPU:
Adreno 730, optimizada para gráficos avanzados y gaming de alta calidad.


### Telefono 3

Microsoft Surface Duo
RAM:
6 GB de RAM LPDDR4X.

Almacenamiento interno:
Variantes de 128 GB y 256 GB.
Tecnología UFS 3.0 para buenas velocidades de lectura y escritura, pero no tan rápida como UFS 3.1 o UFS 4.0.

Procesador:
Chipset: Qualcomm Snapdragon 855, un procesador de gama alta de la generación anterior, diseñado para smartphones premium.
GPU: Adreno 640, optimizada para gráficos decentes, pero no tan potente como las versiones más recientes de Adreno.

### Teléfono 2
Oneplus 12
RAM:
12 GB de RAM LPDDR5.

Almacenamiento interno:
Variantes de 128 GB, 256 GB y 512 GB.
Tecnología UFS 4.0 para velocidades de lectura y escritura más rápidas que UFS 3.1.

Procesador:
Chipset: Qualcomm Snapdragon 8 Gen 3 (última versión del procesador de gama alta de Qualcomm).
GPU: Adreno 740, optimizada para gráficos avanzados y experiencias de gaming de alta calidad.



## Gráfica

### Ejes:
- En el eje vertical (izquierdo) tienes el consumo de memoria (en MB).
- En el eje horizontal tienes el tiempo transcurrido.

### Colores:
- Azul oscuro: Representa la memoria ocupada por el heap de tu app (objetos en memoria dinámica).
- Azul claro: Memoria asignada, pero potencialmente libre para reutilización.
- Verde, rosa, etc.: Diferentes componentes de memoria, como gráficos, código, pila (stack), etc.
Puntos marcados en la gráfica:
Los puntos azules probablemente marcan eventos importantes como recolecciones de basura (GC) o asignaciones grandes.

### Tabla de Memoria (Parte inferior)

La tabla clasifica los objetos en la memoria por tipo de clase y te da una idea de cuáles ocupan más espacio o son asignados con mayor frecuencia.

Columnas:
- Allocations/Deallocations: Cuántos objetos se han creado y liberado.
- Total Count: El número total de instancias activas en un momento dado.
- Shallow Size: Tamaño total ocupado por estos objetos (directo, sin dependencias).
- Shallow Size (Delta): Cambio en el tamaño durante el intervalo seleccionado.

## Historias

# HUO1 y H02 - Albúm

Teléfono 1
![Screenshot 2024-11-17 at 9 56 34 p m](https://github.com/user-attachments/assets/95d59adb-c1dc-4e53-afd8-0818c1b94ab1)

Teléfono 2

![Screenshot 2024-11-17 at 10 36 18 p m](https://github.com/user-attachments/assets/9c3cdf4b-94d9-432f-9080-b18861eaa9cc)

Teléfono 3
![Screenshot 2024-11-17 at 10 41 37 p m](https://github.com/user-attachments/assets/97d5eb90-db7c-4fe3-9e8e-0f46e4da6529)


- float[] (Array de flotantes): Ocupa la mayor cantidad de memoria en el heap (2,959,139 bytes).
- Object[] y byte[]: También tienen un uso considerable en términos de tamaño total.
- Componentes relacionados con Compose como LayoutNode y LayoutModifierNodeCoordinator también ocupan memoria significativa, lo cual es normal en aplicaciones que usan Jetpack Compose.

Posible Análisis:

Crecimiento del heap: Parece haber un crecimiento constante del heap sin una reducción significativa. Esto podría ser un indicio de:
- Objetos que no están siendo recolectados correctamente porque hay referencias persistentes.
- Objetos específicos que monitorear:
- El uso alto de float[] podría indicar estructuras de datos o cálculos matemáticos intensivos.

Componentes de Compose (como LayoutNode) pueden ser normales si tu UI es compleja, pero debes asegurarte de que las vistas antiguas se destruyan adecuadamente al navegar.


# H03 y H04 - Artistas

Teléfono 1

![image](https://github.com/user-attachments/assets/df70a2db-4621-4f31-87ab-315b8c5f3a09)

Teléfono 2

![Screenshot 2024-11-17 at 10 37 55 p m](https://github.com/user-attachments/assets/77307496-a526-44ba-85f7-acefbb9ff8a2)

Teléfono 3
![Screenshot 2024-11-17 at 10 43 02 p m](https://github.com/user-attachments/assets/03dbda31-c4ae-475c-a64b-fa0ccc5daa1a)


- Crecimiento controlado: La gráfica muestra que el consumo de memoria tiene un crecimiento más gradual comparado con la anterior captura. El uso del heap es más estable, lo que sugiere que este flujo tiene mejor manejo de memoria.
- Recolección de basura (GC): Hay puntos en los que la memoria asignada disminuye (marcados con íconos de bote de basura). Esto indica que el Garbage Collector está funcionando correctamente.
- El heap parece liberar memoria en cada ciclo de GC, lo cual es ideal para evitar pérdidas de memoria (memory leaks).
- Tamaño total: El total de memoria asignada (incluyendo Java, gráficos y código) es de 181.7 MB, con 76 MB dedicados a memoria nativa y 21.1 MB a Java.

Tabla de Memoria

float[] (Arrays de flotantes):
Este tipo de objeto sigue ocupando una gran cantidad de memoria (1,749,036 bytes).
Esto puede estar relacionado con datos de UI, cálculos matemáticos, o animaciones en tiempo real. Podrías revisar si este uso puede optimizarse.
byte[]:

Tiene un tamaño significativo (731,504 bytes). Este uso puede estar asociado con buffers, datos serializados, o cargas de datos en red. Es normal, pero vale la pena revisar si se liberan correctamente tras su uso.
PointerInputChange (Compose UI):

Este objeto pertenece a Jetpack Compose y está relacionado con eventos de entrada táctil. Su tamaño es menor (95,904 bytes) pero puede crecer si el flujo tiene interacciones frecuentes.
Otros objetos clave:

- Object[], ArrayList, y String: Son comunes en cualquier aplicación y ocupan cantidades moderadas de memoria.
Message (android.os): Son mensajes encolados, posiblemente relacionados con eventos del sistema o de la interfaz.


# HU05

Teléfono 1
![Screenshot 2024-11-17 at 10 10 11 p m](https://github.com/user-attachments/assets/df8586e0-f8d5-4fae-8211-c9c2b49c8b6d)
Teléfono 2
![Screenshot 2024-11-17 at 10 39 21 p m](https://github.com/user-attachments/assets/e3f8e921-c52b-4406-acaf-f4f55090b126)

Teléfono 3:

![Screenshot 2024-11-17 at 10 44 03 p m](https://github.com/user-attachments/assets/df8245db-e43e-4c56-be60-5e2076f8af82)

Gráfica de Consumo de Memoria

- Tendencia estable: El consumo total de memoria es estable en este flujo, con ligeros incrementos y disminuciones, lo que refleja un buen manejo de memoria y recolecciones de basura periódicas.

- Garbage Collector (GC): Hay eventos claros de GC (ícono del bote de basura) en el que la memoria se libera parcialmente. Esto indica que el sistema está recuperando recursos correctamente.

Tabla de Memoria

La tabla resalta las clases con mayor consumo de memoria y permite identificar áreas para optimización.

Objetos destacados:
- float[] (Arrays de flotantes): Sigue siendo el mayor consumidor de memoria con 1,638,596 bytes.
Esta tendencia persiste en los otros flujos. Este tipo genérico puede deberse a estructuras de datos complejas, colecciones dinámicas o uso excesivo de objetos intermedios.

- int[] y long[]: Ambos ocupan cantidades moderadas de memoria. Son comunes en aplicaciones con lógica intensiva o datos indexados.

- Jetpack Compose Nodes: Objetos como SemanticsNode, LayoutNode, InnerNodeCoordinator, y LayoutModifierNodeCoordinator ocupan memoria significativa. Estos están relacionados con la representación de la interfaz de usuario en Compose y podrían crecer según la complejidad de la UI.

- Cleaner (sun.misc): Este objeto está asociado con la limpieza de recursos.

# HU06

Teléfono 1
<img width="1402" alt="Screenshot 2024-11-30 at 2 57 37 a m" src="https://github.com/user-attachments/assets/94d1fd0b-021f-4d69-a53c-6a97348560f9">

Teléfono 2
<img width="1402" alt="Screenshot 2024-11-30 at 3 04 11 a m" src="https://github.com/user-attachments/assets/e01a1fa3-231a-4d7b-be87-6f38b32aef2b">

Teléfono 3
<img width="1402" alt="Screenshot 2024-11-30 at 3 04 53 a m" src="https://github.com/user-attachments/assets/83b63c3a-cf22-46f0-a348-1899f4ddf76d">


Gráfica de Consumo de Memoria

La gráfica muestra un consumo de memoria relativamente estable a lo largo del tiempo, con algunos picos ocasionales.
Componentes Principales: La mayor parte de la memoria es consumida por "Others" (otros), seguido de Java y Native. Esto sugiere que podría haber objetos o estructuras de datos no identificados que están ocupando un espacio significativo.
Fugas de Memoria Potenciales: Los picos en la gráfica podrían indicar fugas de memoria, es decir, situaciones en las que objetos ya no necesarios no están siendo liberados por el recolector de basura.

Tabla de Memoria

Objetos Dominantes: Los objetos que más memoria consumen son app heap, float, byte, String, y varios arrays.
ArrayLists: La presencia de numerosos ArrayLists sugiere que se están utilizando para almacenar grandes cantidades de datos. Esto puede ser eficiente para algunas operaciones, pero si no se gestionan correctamente pueden llevar a un consumo excesivo de memoria.
Objetos Destacados y Acciones de Mejora:

- app heap: Este es un término general y podría referirse a una variedad de objetos. Es importante investigar más a fondo para identificar qué objetos específicos están incluidos aquí.
- float, byte, String: Estos tipos de datos primitivos y objetos String suelen ser comunes en aplicaciones. Sin embargo, si se están creando una gran cantidad de objetos pequeños, puede ser útil implementar mecanismos de reutilización o almacenamiento en caché para reducir el consumo de memoria.

Acciones de Mejora Generales:

- Profiling Continuo: Utilizar el perfilador de memoria de forma regular para monitorear el consumo de memoria y detectar problemas a tiempo.
- Análisis de Código: Revisar el código en busca de posibles fugas de memoria, uso ineficiente de objetos y oportunidades de optimización.
- Herramientas de Análisis: Utilizar herramientas de análisis de código estático para identificar problemas potenciales.
- Pruebas de Estrés: Realizar pruebas de estrés para simular cargas de trabajo pesadas y evaluar el comportamiento de la aplicación bajo presión.
- Optimización de Imágenes y Recursos: Reducir el tamaño de las imágenes y otros recursos para disminuir el consumo de memoria.
- Limpieza de Recursos: Asegurarse de liberar los recursos (como bitmaps, conexiones de base de datos, etc.) cuando ya no sean necesarios.

# HU07

Telefono 1
![Screenshot 2024-11-27 at 3 51 19 p m](https://github.com/user-attachments/assets/3721bf3a-c17d-40d8-9c11-59bc361d0bde)

Telefono 2

![Screenshot 2024-11-27 at 4 34 43 p m](https://github.com/user-attachments/assets/c2aa58b4-9fd9-4c0f-911c-1abf6c9e0aac)


Telefono 3
![Screenshot 2024-11-27 at 4 30 26 p m](https://github.com/user-attachments/assets/7c368c6c-8efc-4385-871b-baa95e9a3742)


Gráfica de Consumo de Memoria

- La gráfica muestra el uso total de memoria (234.4 MB), dividida entre Java (24.9 MB), nativa (119.2 MB), gráficos (2.3 MB), y otras categorías. 
- Hay un patrón cíclico en el consumo de memoria, con picos y descensos regulares, indicando que el recolector de basura (GC) está liberando memoria de manera periódica.
- Aunque la memoria se limpia cíclicamente, el consumo promedio se mantiene en niveles altos, lo cual podría generar problemas en dispositivos con poca memoria disponible.

La línea discontinua marca las asignaciones acumuladas (~496,372 asignaciones), mostrando que la app realiza asignaciones intensivas.

Tabla de Memoria

Principales clases asignadas:
- Object[]: 305,738 asignaciones y un total de 17.3 MB en memoria.
- int[]: 60,149 asignaciones ocupando 2.1 MB.
- String: 19,613 asignaciones, ocupando ~1.25 MB.
- Objetos de Jetpack Compose (LayoutNode, SemanticsNode, InnerNodeCoordinator): Persisten con asignaciones altas y consumo constante (~325 KB por clase).
- El bajo número de desasignaciones en algunas clases (como String o int[]) sugiere que estos objetos permanecen en uso por más tiempo del necesario o no se liberan eficientemente.

Objetos Destacados

-Object[] Utilizado comúnmente para almacenar datos en colecciones como ArrayList o HashMap. 
Las asignaciones son muy altas (305,738), lo que indica un uso intensivo.
- int[] y float[]: Probablemente asociados con cálculos gráficos o estructuras de datos utilizadas frecuentemente.

- Objetos de Jetpack Compose (LayoutNode, SemanticsNode): Estos objetos parecen persistir incluso cuando no deberían, posiblemente debido a composiciones excesivas.
- Cadenas (String): Las cadenas son utilizadas ampliamente, pero su alta cantidad de asignaciones puede deberse a transformaciones repetitivas, como formateos.


Acciones de Mejora:
- Reducir asignaciones innecesarias: Identificar procesos que crean objetos repetidamente (como vistas, cadenas de texto, o datos temporales) y reutilizar objetos en lugar de crear nuevos.
- Minimizar cargas iniciales: Implementar lazy loading para diferir la creación de objetos pesados (como vistas o listas largas) hasta que sean estrictamente necesarios.
Analizar el comportamiento del GC: Usar el Profiler para evaluar cómo y cuándo se activa el recolector de basura para ajustar el uso de memoria y reducir pausas.

Optimización de datos primitivos:

- Usar estructuras de datos más eficientes, como SparseArray en lugar de HashMap para evitar uso excesivo de int[] o Object[].
Evitar conversiones innecesarias de datos (por ejemplo, evitar transformar números en cadenas repetidamente).
Optimización de cadenas (String):

- Minimizar la creación de cadenas temporales en cálculos o logs repetitivos.
Usar StringBuilder en lugar de concatenaciones en bucles o procesos iterativos.
Optimización de objetos de Compose:

- Revisar el uso de recomposiciones innecesarias. Usar remember o key para evitar regenerar nodos de UI.
Analizar si las instancias de nodos de Compose (como LayoutNode o SemanticsNode) están correctamente limpiadas tras cambios de estado o navegación.

# HU08

Teléfono 1:
![image](https://github.com/user-attachments/assets/510ea5ac-3c6f-484e-bd3b-4aa7f0567b83)

Telefono 2:
<img width="1402" alt="Screenshot 2024-11-30 at 3 18 25 a m" src="https://github.com/user-attachments/assets/04c31aca-6386-495a-8a26-7eca60890cc3">

Telefono 3:
<img width="1402" alt="Screenshot 2024-11-30 at 3 19 31 a m" src="https://github.com/user-attachments/assets/6b12bec5-76ed-4831-89a4-27af3b3a7789">



Análisis de la Gráfica:

La gráfica muestra un crecimiento constante en el consumo de memoria, con algunos picos pronunciados. Esto sugiere que podría haber una fuga de memoria o un uso ineficiente de los recursos.
Picos de Memoria: Los picos más altos indican momentos en los que la aplicación está utilizando una cantidad significativa de memoria, posiblemente debido a operaciones intensivas o a la creación de muchos objetos.
Estabilización Final: Es interesante observar que hacia el final de la gráfica, el consumo de memoria se estabiliza. Esto podría indicar que se ha resuelto algún problema que estaba causando el aumento continuo.

Análisis de la Tabla:

Objetos Dominantes: Los objetos app heap, float, byte, String y varios arrays siguen siendo los principales consumidores de memoria.
Aumento Significativo: Los valores numéricos en las columnas de "Allocations" y "Total Count" han aumentado considerablemente en comparación con la gráfica anterior, lo que confirma el crecimiento general del consumo de memoria.
Comparación con la Gráfica Anterior:

Mayor Crecimiento: En esta gráfica, el crecimiento del consumo de memoria es más evidente y constante en comparación con la anterior.
Picos Más Pronunciados: Los picos en esta gráfica son más altos y más frecuentes, lo que indica una mayor presión sobre la memoria.
Estabilización Final: A diferencia de la gráfica anterior, esta muestra una estabilización del consumo de memoria hacia el final, lo que podría indicar una corrección en el código.
Posibles Causas del Aumento de Memoria:

Fugas de Memoria: Es probable que haya objetos que no se estén liberando correctamente, lo que provoca una acumulación constante de memoria.
Carga de Datos Excesiva: La aplicación podría estar cargando una gran cantidad de datos en memoria sin necesidad.
Algoritmos Ineficientes: Algunos algoritmos pueden ser ineficientes en términos de uso de memoria, especialmente cuando se trabaja con grandes conjuntos de datos.

Problemas con Colecciones: El uso incorrecto de colecciones como ArrayLists puede llevar a un consumo excesivo de memoria.

Acciones a Tomar:

- Identificar la Fuente de las Fugas: Utilizar herramientas de profiling más avanzadas para identificar los objetos que no se están liberando y las líneas de código responsables.
- Optimizar el Código: Revisar el código en busca de secciones que puedan estar causando un uso excesivo de memoria y buscar alternativas más eficientes.
- Reducir la Carga de Datos: Si la aplicación está cargando demasiados datos en memoria, considerar cargar solo los datos necesarios en un momento dado.
- Utilizar Colecciones Adecuadas: Elegir las colecciones adecuadas para cada tipo de dato y evitar el uso excesivo de ArrayLists.
- Implementar Mecanismos de Limpieza: Asegurarse de liberar los recursos (como bitmaps, conexiones de base de datos, etc.) cuando ya no sean necesarios.


# HU09

Telefono 1:
![image](https://github.com/user-attachments/assets/7901b3cb-a798-4aa9-a115-4c39916e3023)

Teléfono 2
<img width="1402" alt="Screenshot 2024-11-30 at 2 57 37 a m" src="https://github.com/user-attachments/assets/37dd766f-c084-4f59-95dc-839e7fa2ee5b">

Telefono 3
<img width="1402" alt="Screenshot 2024-11-30 at 3 16 57 a m" src="https://github.com/user-attachments/assets/0bd11737-0d34-4cc7-9b9b-8d66236c8304">


Análisis de la Gráfica:

- La gráfica muestra un crecimiento constante en el consumo de memoria, con un pico muy pronunciado alrededor del tiempo 20.000. Después de este pico, el consumo de memoria disminuye significativamente.
- Picos de Memoria: El pico más alto indica un momento en el que la aplicación está utilizando una cantidad extremadamente alta de memoria, posiblemente debido a una operación intensiva o a la creación de una gran cantidad de objetos.
- Caída Brusca: Después del pico, se observa una caída abrupta en el consumo de memoria, lo que sugiere que se ha liberado una gran cantidad de objetos.

Análisis de la Tabla:

Objetos Dominantes: Los objetos app heap, float, byte, String y varios arrays siguen siendo los principales consumidores de memoria.

Aumento Significativo: Los valores numéricos en las columnas de "Allocations" y "Total Count" han aumentado considerablemente en comparación con las gráficas anteriores, lo que confirma el crecimiento general del consumo de memoria.
Comparación con las Gráficas Anteriores:

Pico Más Pronunciado: El pico de memoria en esta gráfica es mucho más alto y más localizado en el tiempo en comparación con las anteriores.
Caída Abrupta: La caída en el consumo de memoria después del pico es más pronunciada en esta gráfica.
Posibles Causas del Pico de Memoria y la Caída:

Carga de Datos Masiva: Es posible que en el momento del pico, la aplicación haya cargado una cantidad enorme de datos en memoria, como imágenes, archivos o bases de datos.
Operación Intensiva: Podría haberse ejecutado una operación que requiriera una gran cantidad de recursos de memoria, como un cálculo complejo o una renderización gráfica.
Fugas de Memoria Temporales: Es posible que se hayan producido fugas de memoria durante un período corto, pero que luego hayan sido corregidas, lo que explicaría la caída en el consumo de memoria.
Liberación Intencionada de Memoria: La aplicación podría haber liberado intencionalmente una gran cantidad de objetos después del pico, por ejemplo, al cerrar una actividad o limpiar la caché.

Acciones a Tomar:

- Analizar el código de la aplicación en la zona temporal del pico para identificar qué operación se estaba ejecutando y qué objetos se estaban creando.
- Verificar Fugas de Memoria: Utilizar herramientas de profiling para identificar si hay objetos que no se están liberando correctamente en esa sección del código.
- Optimizar el Manejo de Datos: Si la causa es la carga de datos excesiva, explorar formas de cargar los datos de manera más eficiente, por ejemplo, utilizando técnicas de paginación o cargando solo los datos necesarios.
- Mejorar la Eficiencia de los Algoritmos: Si la causa es una operación intensiva, buscar algoritmos más eficientes para realizar esa tarea.
- Asegurarse de que la aplicación libera los recursos de manera adecuada cuando ya no sean necesarios.


