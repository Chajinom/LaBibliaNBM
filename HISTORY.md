# Project history / Historia del proyecto

<p align="center">
  <a href="#espanol"><strong>Español</strong></a>
  |
  <a href="#english"><strong>English</strong></a>
</p>

<a id="english"></a>

## English

LaBibliaNBM began with a practical frustration: many contemporary Spanish Bibles cannot be freely copied, printed, embedded in software, adapted or distributed commercially without navigating permissions, licenses or subscriptions.

The project set out to answer a simple question:

> What would it take to produce a readable contemporary Spanish Bible paraphrase that anyone could use, translate and build upon without asking permission?

### From public-domain text to contemporary paraphrase

The work began from the old public-domain Reina-Valera tradition. That text provided a historical Spanish biblical base, but it was not enough simply to modernize individual words. The goal was not another archaic-sounding revision. The goal was a text that could be read aloud naturally and understood by contemporary Latin American readers.

That required several distinct layers of work:

- modernizing archaic vocabulary and syntax;
- preserving factual details such as names, ages, numbers, measurements and places;
- creating a consistent editorial voice;
- deciding how dialogue, family speech, legal passages, poetry, prophecy and divine speech should sound;
- separating continuous-reading text from verse-by-verse reference text;
- documenting repeated editorial decisions so later books would remain consistent with earlier ones.

### An iterative editorial process

The project passed through multiple working editions. The public numbers in this repository — **v29** for verses and **v31** for pericopes — are not the number of times a button was pressed. They are the visible end of a much longer chain of drafts, corrections, restructuring and review.

Over time, the project developed rules for questions such as:

- how to keep a conversational voice without losing the meaning of the passage;
- when to use solemn language and when to use ordinary family speech;
- how to handle Hebrew names, wordplays, measurements and difficult textual readings;
- how to avoid turning the narrator into a commentator;
- how to keep Spanish neutral enough for readers across Latin America;
- how to preserve the structure of Scripture while making the prose readable today.

Artificial intelligence was used as an editorial assistant during drafting and auditing, but the project was guided by human editorial judgment. The process also required custom tooling. **BibleParaphrase Studio** grew out of that need: a workspace for organizing, reviewing and producing biblical paraphrase more systematically.

### Two public formats

The project eventually produced two complementary forms of the text:

1. a **pericope edition**, organized by scenes and designed for continuous reading;
2. a **verse-by-verse edition**, designed for lookup, applications, search and technical reuse.

These formats overlap in purpose but are not mechanically identical. They represent different editorial states and different ways of reading the same project.

### Verification before publication

Before the first public release, the published snapshot was checked structurally:

- 66 biblical books in each format;
- 1,189 chapter headings in the verse-by-verse edition;
- 31,102 contiguous verse markers;
- 2,287 pericope headings, reference anchors and separators in the pericope edition;
- no empty biblical book files;
- no internal intermediate drafts in the public repository.

These checks do not mean the text is finished. Editorial review continues. They mean that the published snapshot is structurally complete enough for people to inspect, use, correct, translate and improve.

### Why the process is public

The history is shared because LaBibliaNBM is not only a text; it is also an experiment in open biblical publishing. The project shows that a contemporary paraphrase can be produced iteratively, audited carefully and released in a way that allows others to build upon it.

This history is intentionally high-level. It describes the editorial method without publishing internal drafts, private working notes or source materials that are not part of the open text.

### The road ahead

The next steps depend in part on the community:

- correcting mistakes;
- improving clarity and readability;
- testing the text in real applications;
- creating audio, print and digital editions;
- translating the text into other languages — the English pericope draft already includes the complete New Testament;
- building tools that make the Bible more accessible.

The hope is simple: that the Bible may be read, shared and translated more freely.

---

<a id="espanol"></a>

## Español

LaBibliaNBM comenzó con una frustración práctica: muchas Biblias contemporáneas en español no pueden copiarse, imprimirse, integrarse en software, adaptarse o distribuirse comercialmente sin pasar por permisos, licencias o suscripciones.

El proyecto nació para responder una pregunta sencilla:

> ¿Qué haría falta para producir una paráfrasis bíblica contemporánea en español que cualquiera pudiera usar, traducir y reutilizar sin pedir permiso?

### De un texto de dominio público a una paráfrasis contemporánea

El trabajo comenzó desde la tradición antigua de la Reina-Valera, de dominio público. Ese texto ofrecía una base bíblica histórica en español, pero no bastaba con modernizar palabras sueltas. La meta no era producir otra revisión con sonido arcaico. La meta era crear un texto que pudiera leerse en voz alta con naturalidad y ser entendido por lectores latinoamericanos contemporáneos.

Eso exigió varias capas distintas de trabajo:

- modernizar vocabulario y sintaxis arcaicos;
- preservar datos factuales como nombres, edades, números, medidas y lugares;
- crear una voz editorial consistente;
- decidir cómo debían sonar el diálogo, la conversación familiar, las leyes, la poesía, la profecía y la voz de Dios;
- separar el texto de lectura continua del texto versículo por versículo;
- documentar decisiones editoriales repetidas para que los libros posteriores fueran coherentes con los anteriores.

### Un proceso editorial iterativo

El proyecto pasó por múltiples ediciones de trabajo. Los números públicos de este repositorio —**v29** para versículos y **v31** para perícopas— no representan la cantidad de veces que se presionó un botón. Son el resultado visible de una cadena mucho más larga de borradores, correcciones, reestructuración y revisión.

Con el tiempo, el proyecto desarrolló reglas para preguntas como estas:

- cómo mantener una voz conversacional sin perder el sentido del pasaje;
- cuándo usar un registro solemne y cuándo usar lenguaje familiar cotidiano;
- cómo tratar nombres hebreos, juegos de palabras, medidas y lecturas textualmente difíciles;
- cómo evitar que el narrador se convierta en comentarista;
- cómo mantener un español suficientemente neutro para lectores de toda América Latina;
- cómo preservar la estructura de la Escritura mientras la prosa se vuelve legible hoy.

La inteligencia artificial se usó como asistente editorial durante la redacción y la auditoría, pero el proyecto fue guiado por criterio editorial humano. El proceso también necesitó herramientas propias. **BibleParaphrase Studio** nació de esa necesidad: un espacio de trabajo para organizar, revisar y producir paráfrasis bíblicas de forma más sistemática.

### Dos formatos públicos

El proyecto finalmente produjo dos formas complementarias del texto:

1. una **edición por perícopas**, organizada por escenas y pensada para lectura continua;
2. una **edición versículo por versículo**, pensada para consulta, aplicaciones, búsqueda y reutilización técnica.

Estos formatos comparten propósito, pero no son mecánicamente idénticos. Representan estados editoriales distintos y dos maneras diferentes de leer el mismo proyecto.

### Verificación antes de publicar

Antes de la primera publicación abierta, la entrega fue verificada estructuralmente:

- 66 libros bíblicos en cada formato;
- 1.189 encabezados de capítulo en la edición versículo por versículo;
- 31.102 marcadores de versículo contiguos;
- 2.287 títulos, anclas de referencia y separadores en la edición por perícopas;
- ningún libro bíblico vacío;
- ningún borrador intermedio interno en el repositorio público.

Estas verificaciones no significan que el texto esté terminado. La revisión editorial continúa. Significan que la entrega publicada está estructuralmente completa para que las personas puedan inspeccionarla, usarla, corregirla, traducirla y mejorarla.

### Por qué se cuenta el proceso

La historia se comparte porque LaBibliaNBM no es solamente un texto; también es un experimento de publicación bíblica abierta. El proyecto muestra que una paráfrasis contemporánea puede producirse iterativamente, auditarse cuidadosamente y publicarse de una manera que permita a otros construir sobre ella.

Esta historia es intencionalmente panorámica. Describe el método editorial sin publicar borradores internos, notas privadas de trabajo ni materiales fuente que no forman parte del texto abierto.

### El camino por delante

Los próximos pasos dependen en parte de la comunidad:

- corregir errores;
- mejorar claridad y legibilidad;
- probar el texto en aplicaciones reales;
- crear ediciones de audio, impresión y formatos digitales;
- traducir el texto a otros idiomas — el borrador inglés de las perícopas ya incluye el Nuevo Testamento completo;
- construir herramientas que hagan la Biblia más accesible.

La esperanza es sencilla: que la Biblia pueda leerse, compartirse y traducirse con mayor libertad.
