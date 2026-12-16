# Guion y planificación de SIE-Grutinet

**Coordinación** · Álvaro · [A2-01](https://trello.com/c/qbpA9Kib)

Guion inicial basado en la [definición del proyecto](../A1-analisis/05-proyecto.md), los [requisitos de la A1](../A1-analisis/06-requisitos.md) y las tareas del [tablero de Trello](https://trello.com/b/dWRUsyuO/sie-grutinet-grupo-3-proyecto-intermodular).

## Trabajo de la actividad A2

| Tarjeta | Fase | Tarea | Responsable | Módulo relacionado | Depende de | Duración estimada |
| --- | --- | --- | --- | --- | --- | --- |
| A2-01 | Análisis | Revisar el alcance de la A1 y consolidar el guion | Álvaro | Proyecto Intermodular | A1 | 35 min |
| A2-02 | Viabilidad | Identificar condicionantes fiscales | Alex | Proyecto Intermodular | A2-01 | 25 min |
| A2-03 | Viabilidad | Identificar condicionantes laborales | Mauro | Proyecto Intermodular | A2-01 | 25 min |
| A2-04 | Viabilidad | Evaluar riesgos del CPD, cableado y almacén | Adam | Proyecto Intermodular / Hardware | A2-01 | 25 min |
| A2-05 | Viabilidad | Localizar y justificar una ayuda real | Iván | Proyecto Intermodular | A2-01 | 30 min |
| A2-20 | Seguimiento | Reunir evidencias y preparar el comentario del 14/12 | Juan Pablo | Proyecto Intermodular | A2-01. Revisar el avance de A2-02 a A2-05 y del guion técnico | 30 min |
| A2-21 | Entrega final | Integrar y revisar el Plan inicial del proyecto | Juan Pablo | Proyecto Intermodular | A2-02 a A2-05 y revisión del guion A2-06 a A2-19 | 35 min |

Tras revisar el alcance, fiscalidad, personal, prevención y ayudas pueden avanzar en paralelo. Juan Pablo prepara desde el inicio la estructura donde se reunirán las aportaciones. Para cerrar la A2, el grupo revisa el plan y las evidencias disponibles.

## Plan de ejecución del proyecto

Estas tareas se detallan en la A2 para ordenar la ejecución posterior de SIE-Grutinet. Los responsables de ejecución son los propuestos en el guion del tablero y el grupo deberá validar sus estimaciones.

| Tarjeta | Fase | Tarea | Responsable | Módulo relacionado | Depende de | Duración estimada |
| --- | --- | --- | --- | --- | --- | --- |
| A2-06 | Diseño | Dimensionar equipos, almacenamiento, CPD y SAI | Adam | Hardware | A2-01, A2-02 y A2-04 | 3 h |
| A2-07 | Diseño | Diseñar LAN, Wi-Fi y segmentación | Alex | Redes | A2-01 y A2-04 | 3 h |
| A2-08 | Diseño | Diseñar catálogo, inventario, pedidos y ventas | Juan Pablo | Bases de Datos | A2-01 | 3 h |
| A2-09 | Diseño | Definir servicios, permisos y recuperación | Mauro | Sistemas Operativos | A2-06 y A2-07 | 3 h |
| A2-10 | Preparación | Preparar el entorno de pruebas | Adam | Hardware / Sistemas Operativos | A2-04, A2-06, A2-07 y A2-09 | 3 h |
| A2-11 | Implantación | Implantar red y validar cobertura del almacén | Alex | Redes | A2-07 y A2-10 | 4 h |
| A2-12 | Implantación | Montar identidad, archivos y acceso remoto | Mauro | Sistemas Operativos | A2-09, A2-10 y A2-11 | 5 h |
| A2-13 | Implantación | Preparar base de datos e importación de prueba | Juan Pablo | Bases de Datos | A2-08 y A2-10 | 4 h |
| A2-14 | Implantación | Probar el flujo de stock, pedidos e incidencias | Iván | Aplicaciones web / Bases de Datos | A2-11, A2-12 y A2-13 | 6 h |
| A2-15 | Implantación | Incorporar informes, logística, CRM y portal | Juan Pablo | Aplicaciones web / Bases de Datos | A2-12 y A2-13 | 8 h |
| A2-16 | Implantación | Configurar monitorización, copias y réplica | Mauro | Sistemas Operativos / Redes | A2-11, A2-12 y A2-13 | 4 h |
| A2-17 | Pruebas | Verificar red, accesos, continuidad y recuperación | Adam | Hardware / Redes / Sistemas Operativos | A2-11, A2-12 y A2-16 | 4 h |
| A2-18 | Pruebas | Ejecutar pruebas de aceptación del negocio | Iván | Aplicaciones web / Bases de Datos | A2-14 y A2-15 | 4 h |
| A2-19 | Documentación | Documentar operación y traspaso a Sistemas | Álvaro | Proyecto Intermodular / varios módulos | A2-17 y A2-18 | 3 h |

La infraestructura de pruebas habilita la red, los servicios y la carga de datos. El flujo de pedidos necesita red, usuarios y base de datos. El cierre técnico exige evidencias de las pruebas de infraestructura y del funcionamiento de la aplicación.
