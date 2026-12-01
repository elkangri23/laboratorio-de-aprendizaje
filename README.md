# Laboratorio de aprendizaje

Un espacio para probar arquitecturas, patrones y tipos de aplicación mediante proyectos pequeños, cada uno con un objetivo de aprendizaje claro.

## Proyectos

| Proyecto | Qué queremos aprender | Brief |
|---|---|---|
| App offline sincronizada | Arquitectura local-first, sincronización y conflictos | [README](01-app-offline-sincronizada/README.md) |
| Sala de espera virtual | Colas, admisión, pruebas de carga y serverless/edge | [README](02-sala-de-espera-virtual/README.md) |
| Chatarra espacial | Diseño de juego 2D y bucle de riesgo/recompensa | [README](03-chatarra-espacial/README.md) |
| Mini central de energía | Telemetría, MQTT y visualización de eventos | [README](04-mini-central-energia/README.md) |
| Bandeja de lectura | Extensiones de navegador y APIs WebExtensions | [README](05-bandeja-de-lectura/README.md) |
| Almacén de movimientos | Event sourcing, replay y proyecciones | [README](06-almacen-de-movimientos/README.md) |

## Estructura

Cada carpeta contiene el brief detallado del proyecto: de qué va, por qué lo hacemos, qué queremos aprender, cómo lo desarrollaríamos y cuándo lo consideraremos terminado.

La estructura actual guarda los briefs dentro de este repositorio. Cuando empecemos a implementar los proyectos, cada uno podrá convertirse en un repositorio independiente y enlazarse aquí como submódulo. Así se podrá trabajar en un proyecto por separado o clonar el laboratorio completo junto con sus módulos:

```bash
git clone --recurse-submodules https://github.com/elkangri23/laboratorio-de-aprendizaje.git
```

## Criterio del laboratorio

Cada demo debe responder a una pregunta técnica concreta, tener un alcance reducido y terminar con una nota sobre qué se ha aprendido, qué límites se han encontrado y qué cambiaría una versión de producción.
