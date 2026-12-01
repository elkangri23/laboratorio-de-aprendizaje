# Laboratorio de aprendizaje

Un espacio para probar arquitecturas, patrones y tipos de aplicación mediante proyectos pequeños, con un objetivo de aprendizaje claro para cada uno.

## Cómo se organizará

Cada proyecto tendrá su propio repositorio de GitHub y podrá trabajarse o descargarse de forma independiente. Este repositorio principal servirá como índice y enlazará los proyectos como submódulos cuando sus repositorios estén creados.

Para clonar el laboratorio junto con todos los proyectos:

```bash
git clone --recurse-submodules URL_DEL_REPOSITORIO
```

## Proyectos propuestos

| Proyecto | Qué se quiere aprender | Estado |
|---|---|---|
| [App offline sincronizada](#1-app-offline-sincronizada) | Persistencia local, sincronización y resolución de conflictos | Brief definido |
| [Sala de espera virtual](#2-sala-de-espera-virtual) | Controlar picos de acceso, capacidad y colas de usuarios | Brief definido |
| [Chatarra espacial](#3-chatarra-espacial) | Crear un juego 2D con partidas cortas y progresión | Brief definido |
| [Mini central de energía](#4-mini-central-de-energía) | Telemetría, IoT y mensajería pub/sub | Brief definido |
| [Bandeja de lectura](#5-bandeja-de-lectura) | Crear una extensión de navegador | Brief definido |
| [Almacén de movimientos](#6-almacén-de-movimientos) | Persistir eventos y reconstruir el estado (*event sourcing*) | Brief definido |

Los proyectos están en fase de definición. Todavía no se han creado sus repositorios ni sus submódulos.

## 1. App offline sincronizada

**Idea.** Una aplicación de escritorio y web para llevar una bitácora compartida de incidencias. Cada versión podrá guardar cambios localmente cuando no tenga conexión y sincronizarlos al volver la red.

**Aprendizajes.** Arquitectura *offline-first/local-first*, almacenamiento local, cola de cambios pendientes, sincronización incremental, reintentos, idempotencia y resolución de ediciones simultáneas. Se probará convergencia avanzada, por ejemplo con CRDT, como parte del mismo proyecto.

**Alcance inicial.** Un espacio de trabajo, registros con título y estado, una app de escritorio, una interfaz web y un servidor que sincroniza los cambios. Evitar inicialmente permisos complejos y funciones de producto no necesarias para probar la sincronización.

**Terminado cuando.** Se puedan editar datos sin conexión en una copia, reconectar y obtener el mismo resultado coherente en la app de escritorio, la web y el servidor.

## 2. Sala de espera virtual

**Idea.** Un sistema de demostración que simula una llegada masiva de personas a una actividad con plazas limitadas. No es una plataforma de venta de entradas.

**Aprendizajes.** Turnos de acceso, orden y caducidad, admisión a ritmo limitado, capacidad, reintentos, métricas, pruebas de carga y tolerancia a fallos. Se distinguirá la cola de personas de las colas de trabajos en segundo plano.

**Fase 1: base tradicional.** Implementar una versión local o autoalojada y generar usuarios sintéticos para medir cuántos esperan, cuántos pasan, latencia y errores.

**Fase 2: serverless/edge.** Comparar la versión tradicional con una entrada distribuida mediante Cloudflare Workers y coordinación con estado por evento usando Durable Objects. Medir cómo escala y dónde aparecen límites o puntos de concentración.

**Terminado cuando.** Bajo una ráfaga de solicitudes, el sistema mantiene el límite de admisiones, evita duplicados y presenta métricas que permiten comparar ambas arquitecturas.

## 3. Chatarra espacial

**Idea.** Un juego 2D de exploración y extracción. Una pequeña sonda recoge piezas valiosas en restos de naves y decide cuándo volver a salvo antes de que el tiempo o los peligros le hagan perder lo recogido.

**Bucle principal.** Explorar, recoger, asumir más riesgo o extraer; usar lo recuperado para desbloquear mejoras y comenzar otra partida.

**Aprendizajes.** Motor 2D, escenas, movimiento, colisiones, enemigos, temporizadores, interfaz, progresión y guardado.

**Alcance inicial.** Una zona, partidas de pocos minutos, una salida, dos tipos de peligro, tres objetos recogibles y unas pocas mejoras. Sin multijugador ni generación compleja de mapas.

**Terminado cuando.** Una partida se pueda completar, extraer recursos, comprar una mejora y comenzar otra con la progresión guardada.

## 4. Mini central de energía

**Idea.** Un panel local que muestra producción y consumo a partir de mediciones simuladas.

**Aprendizajes.** Telemetría, publicación y suscripción, recepción continua de eventos, almacenamiento temporal y representación de datos por tiempo. La integración con dispositivos reales se deja fuera del prototipo inicial.

**Alcance inicial.** Un simulador publica mediciones; un servicio las recibe y almacena; un panel presenta valores actuales y gráficos sencillos.

**Terminado cuando.** El panel muestre datos simulados en directo y recupere el flujo tras una interrupción breve del emisor o de la conexión.

## 5. Bandeja de lectura

**Idea.** Una extensión de navegador para guardar la página actual y el texto seleccionado en una bandeja local de lecturas pendientes.

**Aprendizajes.** Ciclo de vida de una extensión, interacción con páginas, mensajería entre sus componentes, almacenamiento local y permisos mínimos.

**Alcance inicial.** Guardar y borrar elementos, consultar la lista y marcar lecturas como completadas. Sin cuenta ni sincronización con servidor.

**Terminado cuando.** Se pueda guardar una selección desde una página y recuperarla luego desde la extensión, con una solicitud de permisos limitada a lo necesario.

## 6. Almacén de movimientos

**Idea.** Un inventario pequeño cuyo stock no se modifica directamente: se registran entradas, consumos y correcciones, y el estado actual se deriva del historial.

**Aprendizajes.** *Event sourcing*, registro de eventos inmutable, reconstrucción del estado mediante reproducción, proyecciones de lectura y correcciones compensatorias. Se comparará explícitamente con el patrón *outbox*, ya utilizado en otros proyectos.

**Alcance inicial.** Un almacén y pocos tipos de movimiento. Mostrar el historial, el stock actual y la posibilidad de reconstruir una proyección desde cero.

**Terminado cuando.** El estado del inventario pueda reconstruirse únicamente desde los eventos guardados y las correcciones queden visibles en el historial.

## Criterio del laboratorio

Cada demo debe responder a una pregunta técnica concreta, tener un alcance reducido y terminar con una nota sobre qué se ha aprendido, qué límites se han encontrado y qué cambiaría una versión de producción.
# laboratorio-de-aprendizaje
Laboratorio de proyectos pequeños para aprender arquitecturas, patrones y tecnologías.
