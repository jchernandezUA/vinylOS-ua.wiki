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


### Teléfono 2

### Telefono 3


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

# HU07

![Screenshot 2024-11-27 at 3 51 19 p m](https://github.com/user-attachments/assets/3721bf3a-c17d-40d8-9c11-59bc361d0bde)




Análisis del Comportamiento Observado
Crecimiento Gradual de Memoria:

En la gráfica se observa un crecimiento cíclico del uso de memoria, probablemente debido a asignaciones temporales que son limpiadas por el recolector de basura (GC).
Sin embargo, el consumo general de memoria parece mantenerse estable, indicando que el GC está funcionando adecuadamente y no hay evidencia clara de una fuga de memoria significativa.
Número de Asignaciones Elevado:

Algunas clases como Object[], int[], y String tienen un alto número de asignaciones, lo que sugiere que se están creando muchos objetos de forma repetitiva durante la ejecución.
Esto podría deberse a cálculos redundantes, recreación de vistas o estructuras de datos innecesarias.
Persistencia de Objetos de Android Compose:

Los objetos relacionados con Compose, como LayoutNode, SemanticsNode, y InnerNodeCoordinator, tienen asignaciones considerables pero no parecen ser liberados con la frecuencia esperada.
Esto puede ocurrir si los componentes de UI no se eliminan correctamente o si hay composiciones innecesarias.
Eventos del Ciclo de Vida:

Se observan transiciones de actividades como AddAlbumActivity y MainActivity. Es importante garantizar que las actividades y recursos asociados (como listeners o servicios) sean liberados correctamente durante estos cambios.
Acciones para Mejorar el Rendimiento
Reducir Asignaciones Redundantes:

Reutilizar objetos donde sea posible. Por ejemplo, usar pools de objetos para objetos como arreglos (int[]) o estructuras temporales que son reutilizables.
Analizar operaciones que asignen objetos frecuentemente, como la manipulación de cadenas (String), y reemplazarlas con estructuras más eficientes como StringBuilder.
Optimizar Componentes de UI (Jetpack Compose):

Revisar composiciones innecesarias que podrían estar generando objetos adicionales como LayoutNode y SemanticsNode.
Usar herramientas como Compose Metrics para analizar recomposiciones excesivas e identificar componentes que necesitan ser optimizados con remember o derivedStateOf.
Gestionar Recursos Durante Transiciones:

Asegurarse de que las actividades liberen recursos en métodos del ciclo de vida como onDestroy(). Esto incluye:
Cancelar coroutines si se utilizan en ViewModels o actividades.
Desregistrar listeners o receptores (como BroadcastReceiver).
Verificar que los objetos pesados no persistan en memoria innecesariamente.
Monitoreo de Fugas de Memoria:

Usar herramientas como LeakCanary para detectar y depurar posibles fugas de memoria que no son evidentes en este análisis, especialmente en componentes relacionados con Compose.
Optimización del GC:

Si bien el GC parece estar trabajando correctamente, reducir la cantidad de objetos asignados puede mejorar el rendimiento general y reducir pausas del GC.
Revisar operaciones intensivas que se ejecutan en ciclos (por ejemplo, animaciones, cálculos o procesamiento en segundo plano).
Análisis y Pruebas de Escenarios Específicos:

Realizar pruebas bajo escenarios específicos que simulen el uso real de los usuarios, como navegar entre actividades repetidamente o realizar tareas pesadas.
Comparar el consumo de memoria entre sesiones largas para detectar acumulación progresiva.
Herramientas y Estrategias Recomendadas
Memory Profiler: Usar el Heap Dump en el Profiler para identificar qué objetos persisten en memoria después de las actividades principales.

Benchmarking: Medir el impacto de los cambios en la memoria y el rendimiento con herramientas como Jetpack Benchmark.

ProGuard/R8: Asegurar que la configuración de ProGuard/R8 esté optimizada para minimizar el tamaño de las clases y eliminar código innecesario en builds de producción.


