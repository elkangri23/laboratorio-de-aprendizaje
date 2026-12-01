# Laboratorio de aprendizaje

Un espacio para probar arquitecturas, patrones y tipos de aplicación mediante proyectos pequeños, cada uno con un objetivo de aprendizaje claro.

## Proyectos

| Proyecto | Qué queremos aprender | Repositorio |
|---|---|---|
| App offline sincronizada | Arquitectura local-first, sincronización y conflictos | [app-offline-sincronizada](https://github.com/elkangri23/app-offline-sincronizada) |
| Sala de espera virtual | Colas, admisión, pruebas de carga y serverless/edge | [sala-de-espera-virtual](https://github.com/elkangri23/sala-de-espera-virtual) |
| Chatarra espacial | Diseño de juego 2D y bucle de riesgo/recompensa | [chatarra-espacial](https://github.com/elkangri23/chatarra-espacial) |
| Mini central de energía | Telemetría, MQTT y visualización de eventos | [mini-central-energia](https://github.com/elkangri23/mini-central-energia) |
| Bandeja de lectura | Extensiones de navegador y APIs WebExtensions | [bandeja-de-lectura](https://github.com/elkangri23/bandeja-de-lectura) |
| Almacén de movimientos | Event sourcing, replay y proyecciones | [almacen-de-movimientos](https://github.com/elkangri23/almacen-de-movimientos) |

Cada repositorio incluye un `README.md` con el brief: de qué va, qué queremos aprender, cómo lo desarrollaríamos y cuándo lo consideraremos terminado.

## Descargar el laboratorio completo

Clona el repositorio principal junto con sus submódulos:

```bash
git clone --recurse-submodules https://github.com/elkangri23/laboratorio-de-aprendizaje.git
```

Si ya clonaste el repositorio principal sin los proyectos, inicializa los submódulos así:

```bash
git submodule update --init --recursive
```

Cada módulo también se puede clonar y trabajar por separado desde su enlace.

## Criterio del laboratorio

Cada demo debe responder a una pregunta técnica concreta, tener un alcance reducido y terminar con una nota sobre qué se ha aprendido, qué límites se han encontrado y qué cambiaría una versión de producción.
