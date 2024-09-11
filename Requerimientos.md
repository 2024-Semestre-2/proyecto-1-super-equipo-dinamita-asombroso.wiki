Archivo: https://tecdigital.tec.ac.cr/dotlrn/classes/CA/IC6600/S-2-2024.LM.IC6600.60/evaluation/view/Proyecto%201.pdf?revision_id=192984654



## Estructura del Sistema
- [ ] Implementar una minicomputadora con:
  - [ ] Recursos de memoria
  - [ ] Almacenamiento
  - [ ] Dispositivo E/S
  - [ ] CPU

## Carga y Ejecución de Programas
- [ ] Implementar sistema de carga de uno o más archivos .asm
- [ ] Crear un proceso por cada programa cargado
- [ ] Implementar una cola de trabajo para los procesos
- [ ] Crear un Bloque de Control de Procesos (BCP) por cada proceso

## Bloque de Control de Procesos (BCP)
- [ ] Implementar estados del proceso:
  - [ ] Nuevo
  - [ ] Preparado
  - [ ] Ejecución
  - [ ] En espera
  - [ ] Finalizado
- [ ] Almacenar contador del programa (ubicación en memoria)
- [ ] Implementar registros: AC, AX, BX, CX, DX
- [ ] Implementar pila con tamaño de 5 y manejo de desbordamiento
- [ ] Almacenar información contable:
  - [ ] CPU de ejecución
  - [ ] Tiempo de inicio
  - [ ] Tiempo empleado
- [ ] Almacenar información de E/S (lista de archivos abiertos)
- [ ] Implementar enlace al siguiente BCP
- [ ] Almacenar dirección de inicio (Base)
- [ ] Almacenar tamaño del proceso (Alcance)
- [ ] Asignar prioridad al proceso

## Gestión de Memoria
- [ ] Implementar secciones en memoria para:
  - [ ] Procesos a ejecutar
  - [ ] BCPs
  - [ ] Enlaces entre BCPs
- [ ] Implementar el Planificador de trabajos
- [ ] Manejar correctamente la asignación y liberación de memoria
- [ ] Implementar espera cuando no hay espacio en memoria principal

## Características de la Computadora
- [ ] Implementar 1 CPU capaz de ejecutar 5 tareas (tamani dela pila)
- [ ] Implementar registro IR para cada tarea
- [ ] Implementar pantalla para imprimir mensajes
- [ ] Implementar teclado (línea de comando) para entrada de valores
- [ ] Configurar memoria principal (256 kb por defecto)
- [ ] Simular almacenamiento en disco para programas
- [ ] Implementar unidad de almacenamiento configurable (512 kb por defecto)
- [ ] Implementar memoria virtual (64 kb por defecto)
- [ ] Crear archivo de configuración (texto, json, xml, etc.) para memoria principal y secundaria
- [ ] Implementar índice de archivos con nombre y dirección de almacenamiento

## Ejecución y Control
- [ ] Implementar botón "siguiente" para ejecución paso a paso (1 segundo por paso)
- [ ] Implementar modo de ejecución automática (queda a discusión si incluir algún tipo de slider para la velocidad de la ejecución) (también un botón para regresar, una especie de historia)
- [ ] Validar sintaxis de los archivos a cargar (probablemente usar gpt para generar archivos de prueba, no se sabe que archivos se van a usar así que hay que validar bien estos archivos de entrada y el comportamiento).
- [ ] Implementar sistema de interrupciones (E/S)
- [ ] Implementar llamadas al sistema
- [ ] Implementar despachador
- [ ] Manejar cambios de contexto
- [ ] Implementar memoria virtual
- [ ] Implementar multiproceso (FCFS)
- [ ] Implementar estrategia de protección y seguridad (queda pendiente definir que es esto, una contraseña para el sistema operativo?)

## Interfaz y Visualización
- [ ] Mostrar BCP actual en ejecución
- [ ] Visualizar almacenamiento de BCPs en memoria principal
- [ ] Mostrar tiempo de ejecución
- [ ] Visualizar valores de registros (incluyendo IR, AC y PC)
- [ ] Mostrar lista de trabajos y sus estados
- [ ] Visualizar cambios de estado durante la ejecución
- [ ] Implementar menú o medio de configuración
- [ ] Mostrar estadísticas al final de la ejecución:
  - [ ] Proceso
  - [ ] Hora:minuto de inicio
  - [ ] Hora:minuto final
  - [ ] Duración en segundos

## Mini Ensamblador
- [ ] Esto lo vemos más adelante

## Aspectos Generales
- [ ] Documentación
- [ ] Preparar plan de pruebas
- [ ] Realizar pruebas exhaustivas del sistema
- [ ] Optimizar el rendimiento del sistema y modularización