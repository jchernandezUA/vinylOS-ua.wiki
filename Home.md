##  Integrantes

|Nombre|Correo|
|--|--|
|Aaron Nieves|a.nievesj@uniandes.edu.co|
|Jerson Florez|ja.florezr1@uniandes.edu.co|
|José Carlos Hernandez|jc.hernandez23@uniandes.edu.co|
|Nicolas García|ne.garciav1@uniandes.edu.co|

## Acuerdos 
|||
|--|--|
| Metodología | Scrumban|
|Frecuencia de reuniones | 2 por semana (Lunes - Jueves)
|Horario de las reuniones | 19:00 a 19:45 COL.
|Plataforma para reuniones | Slack - Teams|
|Forma de comunicación | Formal Slack - Informal Grupo WhatsApp|
|Herramienta de Gestión | Github|

## Inception

[Sesión 1](https://github.com/jchernandezUA/vinylOS-ua/wiki/Reuniones-Semanal#sesi%C3%B3n-1)

[Sesión 2](https://github.com/jchernandezUA/vinylOS-ua/wiki/Reuniones-Semanal#semana-2)

[Historias de usuario](https://github.com/jchernandezUA/vinylOS-ua/issues?q=is%3Aopen+is%3Aissue+label%3A%22Historia+de+Usuario%22)

[Tareas](https://github.com/jchernandezUA/vinylOS-ua/issues?q=is%3Aopen+is%3Aissue+label%3ATarea)

[Backlog](https://github.com/users/jchernandezUA/projects/5)

[Figma-desing](https://www.figma.com/design/Z7pS9LPwdavlKdjEIockVR/VinylOS?t=FDod100k5x6wzmbU-0)

[Figma-prototype](https://www.figma.com/proto/Z7pS9LPwdavlKdjEIockVR/VinylOS?node-id=143-3516&t=uUPdBfao4b2XBVf2-1)

[Retrospectiva](https://easyretro.io/publicboard/GojAETTB3MRpmIO2MQ72vAwiAQZ2/e48b2c61-9424-414a-b307-5b322abeab69)

## Sprint 1

[Reunión Semana 3](https://github.com/jchernandezUA/vinylOS-ua/wiki/Reuniones-Semanal#semana-3)

[Reunión Semana 4](https://github.com/jchernandezUA/vinylOS-ua/wiki/Reuniones-Semanal#semana-4)

[Estrategías de prueba](https://docs.google.com/document/d/15zDqFgSFNWt160Nv32PwbLhYS_WpinvpeWhJPbwLfUI/edit?usp=sharing)

[Inventario de pruebas exploratorias](https://docs.google.com/spreadsheets/d/1rnO19nhSBDjrzNdtvjGJsFXjyCbl0NOX/edit?gid=1262613204#gid=1262613204)

[Arquitectura sprint 1](https://github.com/jchernandezUA/vinylOS-ua/wiki/Arquitectura)

## Sprint 2

[Reunión Semana 3](https://github.com/jchernandezUA/vinylOS-ua/wiki/Reuniones-Semanal#semana-5)

[Arquitectura sprint 2](https://github.com/jchernandezUA/vinylOS-ua/wiki/Arquitectura)

### Reflexión Iteración 1

Puntos comprometidos: 14
Puntos cumplidos: 14

Burndown chart

![Screenshot 2024-11-17 at 9 23 14 p m](https://github.com/user-attachments/assets/54f73f54-b227-46b9-8214-52b400eeb45d)

![Screenshot 2024-11-17 at 9 27 07 p m](https://github.com/user-attachments/assets/20a46869-165e-4262-a8ae-0fa8f31f3045)

### Micro optimizaciones

[Android Lint](https://developer.android.com/studio/write/lint?hl=es-419)

Se agregó al proyecto el archivo de configuración para [lint](https://github.com/jchernandezUA/vinylOS-ua/blob/main/lint.xml)

Y localmente se puede correr de la siguiente forma

Status antes de optimización:

![Screenshot 2024-11-17 at 9 29 32 p m](https://github.com/user-attachments/assets/b25f971b-4026-43b1-801b-e4b10347b16f)

Status despúes de micro optimizaciones:

![Screenshot 2024-11-17 at 9 48 43 p m](https://github.com/user-attachments/assets/eccd912e-bc53-4a52-9368-febb9550ed54)


Nota: Android studio toma el nombre como TYPO (VynilOS) y la función DTO() como error por nomenclatura.

Windows
`gradlew lint`

Linux, MacOS
`./gradlew lint`

De igual forma se agregó como un step para el workflow [develop](https://github.com/jchernandezUA/vinylOS-ua/blob/main/.github/workflows/develop.yml) por lo que si no encuentra algún warning o error generará un error en la integración y un reporte para sus correcciones.


### Resultados de la estrategia de pruebas

[Estrategías de prueba](https://docs.google.com/document/d/15zDqFgSFNWt160Nv32PwbLhYS_WpinvpeWhJPbwLfUI/edit?usp=sharing)

[Inventario de pruebas exploratorias sprint-2](https://docs.google.com/spreadsheets/d/1rnO19nhSBDjrzNdtvjGJsFXjyCbl0NOX/edit?gid=1262613204#gid=1262613204)

[Pruebas E2E Con Compose Rules](https://github.com/jchernandezUA/vinylOS-ua/tree/main/app/src/androidTest/java/com/uniandes/vynilos)

Como correr las pruebas:

[Aquí](https://github.com/jchernandezUA/vinylOS-ua/tree/main/app/src/androidTest/java/com/uniandes/vynilos) se encuentra la forma de correr las pruebas

[Perfilamiento](https://github.com/jchernandezUA/vinylOS-ua/wiki/Perfilamiento) 



## Sprint 3


### Agilidad

[Retro Sprint 2](https://easyretro.io/publicboard/GojAETTB3MRpmIO2MQ72vAwiAQZ2/8c1076ea-376e-409d-b8fb-3284172b6bf1)

[Reunión Semanal 7](https://github.com/jchernandezUA/vinylOS-ua/wiki/Reuniones-Semanales#semana-7)

[Reunión Semanal 8](https://github.com/jchernandezUA/vinylOS-ua/wiki/Reuniones-Semanales#semana-8)

### Documentación

_**Nota: "La HU09 - Agregar comentarios a Álbum" es un HU adicional  **_

[Estrategías de prueba](https://docs.google.com/document/d/15zDqFgSFNWt160Nv32PwbLhYS_WpinvpeWhJPbwLfUI/edit?usp=sharing)

[Diseño de arquitectura](https://github.com/jchernandezUA/vinylOS-ua/wiki/Arquitectura)

- Estimación Sprint 3 
- Puntos comprometidos: 27
- Puntos completados: 27

Burndown Chart
<img width="652" alt="Screenshot 2024-11-30 at 2 51 02 a m" src="https://github.com/user-attachments/assets/808abe78-4474-4c60-81f3-772a4954721b">


Micro optimizaciones.

Se continuó con el proceso anterior y los mismos scripts previo a la compilacion
https://github.com/jchernandezUA/vinylOS-ua/wiki/Home/_edit#micro-optimizaciones

Se aplicaron micro optimizaciones al final del desarrollo 
Antes: 
<img width="1440" alt="Screenshot 2024-11-30 at 2 02 20 a m" src="https://github.com/user-attachments/assets/e36177ab-620e-49ca-ba09-103236fb2af3">

Después:
<img width="1440" alt="Screenshot 2024-11-30 at 2 44 12 a m" src="https://github.com/user-attachments/assets/f7c7ba04-9947-404f-8773-d982c92ff0d6">


Nota: Android studio toma el nombre como TYPO (VynilOS) y la función DTO() como error por nomenclatura.

 
[Perfilamiento](https://github.com/jchernandezUA/vinylOS-ua/wiki/Perfilamiento) 

[Reporte de accesibilidad](https://github.com/jchernandezUA/vinylOS-ua/wiki/Accesiblidad)

### Resultados de la estrategia de pruebas

[Inventario de pruebas exploratorias sprint-3](https://docs.google.com/spreadsheets/d/1rnO19nhSBDjrzNdtvjGJsFXjyCbl0NOX/edit?gid=1262613204#gid=1262613204)

[Pruebas E2E Con Compose Rules](https://github.com/jchernandezUA/vinylOS-ua/tree/main/app/src/androidTest/java/com/uniandes/vynilos)

Como correr las pruebas:

[Aquí](https://github.com/jchernandezUA/vinylOS-ua/tree/main/app/src/androidTest/java/com/uniandes/vynilos) se encuentra la forma de correr las pruebas