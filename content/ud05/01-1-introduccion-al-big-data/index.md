+++
title = "1. Introducción al Big Data"
weight = 1
+++

## 1.1. ¿Qué es el Big Data?

El término **Big Data** hace referencia a conjuntos de datos tan grandes y complejos (volumen) que las herramientas de software de procesamiento de datos tradicionales no pueden capturarlos, gestionarlos ni procesarlos en un tiempo razonable.

En el contexto de las Tecnologías Habilitadoras Digitales ({{< g "thd" "THD" >}}), el Big Data actúa como un catalizador que permite procesar ingentes cantidades de información para identificar patrones, tendencias y relaciones ocultas que serían indetectables manualmente.

- **Definición:** conjuntos de datos tan extensos y complejos que requieren tecnologías y métodos de procesamiento avanzados, ya que las herramientas convencionales no pueden gestionarlos en un tiempo razonable.
- **Cambio de paradigma:** los datos se generan constantemente (transacciones, sensores, redes, navegación web). Big Data aporta infraestructura y técnicas para convertir ese flujo en información útil.
- **Habilitador de otras tecnologías:** sin grandes volúmenes de datos, tecnologías como la **Inteligencia Artificial** no podrían entrenar ni mejorar modelos de {{< g "ml" "aprendizaje automático" >}}.

## 1.2. Diferencia entre dato e información

Para comprender el valor del Big Data es importante distinguir entre **materia prima (dato)** y **producto final (información)**:

- **Dato (materia prima):** representación simbólica de un atributo o variable. En la economía digital, los datos se comparan con el petróleo: son el recurso básico bruto.
- **Tipos de datos:**
  - **Estructurados:** organizados en tablas y bases de datos tradicionales (p. ej., hojas de cálculo, SQL).
  - **No estructurados:** sin formato predefinido (imágenes, vídeos, audio, texto libre, correos, publicaciones en redes).
  - **Semiestructurados:** formatos intermedios (XML, JSON).
- **Información (producto refinado):** resultado de procesar, limpiar y contextualizar datos para dotarlos de significado. Un dato aislado (p. ej., “25”) no es útil; como información (p. ej., “25 °C en la sala de servidores”) permite tomar decisiones.

> **Importante:** sin datos de calidad, no hay información fiable (principio “Garbage in, garbage out”).

## 1.3. Características del Big Data (las 5 V)

Las “5 V” describen la complejidad y el potencial de un escenario de Big Data:

1. **Volumen:** grandes cantidades de información (de GB a TB, PB o más) generadas continuamente.
2. **Velocidad:** ritmo al que se generan y procesan datos. El análisis debe ser casi en tiempo real.
3. **Variedad:** múltiples fuentes y formatos (texto, imágenes, logs, sensores, audio, vídeo).
4. **Veracidad:** fiabilidad y veracidad de los datos. Datos de calidad ("basura") llevan a decisiones erróneas; por eso la limpieza es crítica antes del análisis.
5. **Valor:** objetivo final: transformar datos en decisiones y mejoras medibles para la organización.

{{< ilustra id="ud05-cinco-v" alt="Las cinco uves del Big Data. Volumen: cuántos datos. Velocidad: con qué rapidez llegan. Variedad: de cuántos tipos. Veracidad: si son fiables. Valor: para qué sirven." pie="Una pregunta por cada V." >}}

<a id="ciclo-vida-dato"></a>
