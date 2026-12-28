# LaBibliaNBM

Una paráfrasis completa de la Biblia en español latinoamericano, escrita para lectura contemporánea: clara, directa y cercana, como si un amigo la contara en un café.

> **Estado:** edición pública en desarrollo. Los 66 libros del canon protestante están incluidos; la revisión editorial continúa.

## Por qué existe

Muchas traducciones bíblicas modernas están protegidas por copyright. Incluso un proyecto gratuito, una aplicación sin fines de lucro o un producto comercial pequeño pueden necesitar permisos, licencias o suscripciones para distribuirlas.

LaBibliaNBM nace para ofrecer una alternativa abierta: un texto bíblico que cualquier persona pueda leer, copiar, imprimir, traducir, adaptar y usar en software, con o sin fines comerciales, sin pedir permiso.

El punto de partida es la tradición Reina-Valera antigua, de dominio público. A partir de esa base, el texto fue modernizado, reelaborado editorialmente y parafraseado en un español latinoamericano actual. Este repositorio publica únicamente el texto editorial abierto, no materiales internos de trabajo ni fuentes protegidas por copyright.

## Qué contiene

### `pericopas/`

Edición por perícopas o escenas, correspondiente a la edición editorial **v31**. Está pensada para lectura continua: agrupa el texto por unidades narrativas o temáticas, con títulos y rangos de referencia.

### `versiculos/`

Edición versículo por versículo, correspondiente a la edición editorial **v29**. Está pensada para consulta, búsqueda, aplicaciones, comparación con otras Biblias y reutilización técnica.

Las dos ediciones comparten el espíritu del proyecto, pero no son necesariamente idénticas palabra por palabra: representan estados distintos del trabajo editorial.

### Convenciones de formato

En `pericopas/`:

- `##` encabeza el título de cada escena.
- `**Libro capítulo:versículo - Libro capítulo:versículo**` indica el rango bíblico.
- `---` separa una perícopa de la siguiente.
- `---CAP---` es un marcador técnico que indica una frontera interna de capítulo cuando una perícopa atraviesa capítulos. Las aplicaciones pueden usarlo para reconstruir la referencia o simplemente omitirlo al mostrar el texto.

En `versiculos/`:

- `## Capítulo N` encabeza cada capítulo.
- `**N**` al inicio de línea marca el número de versículo.

## Licencia: CC0 1.0 Universal

LaBibliaNBM se publica bajo **CC0 1.0 Universal**. En la medida permitida por la ley, el texto se dedica al dominio público.

Esto significa que puedes:

- copiarlo y redistribuirlo;
- imprimirlo;
- traducirlo a otros idiomas;
- adaptarlo, resumirlo o reorganizarlo;
- usarlo en aplicaciones, sitios web, audio, video o inteligencia artificial;
- usarlo con fines comerciales;
- hacerlo sin pedir permiso y sin pagar regalías.

La atribución **no es obligatoria**. Si deseas reconocer el proyecto voluntariamente, puedes citarlo así:

> LaBibliaNBM, texto bíblico abierto en español, CC0 1.0.  
> https://github.com/Chajinom/LaBibliaNBM

## Una invitación a traducirla

Uno de los objetivos de este proyecto es servir como base abierta para nuevas traducciones y adaptaciones. Si traduces LaBibliaNBM a otro idioma, puedes publicar tu trabajo bajo la licencia que prefieras. No estás obligado a usar CC0 ni a mencionar este proyecto, aunque ambas cosas son bienvenidas.

## Advertencia editorial

LaBibliaNBM es una **paráfrasis**, no una traducción literal ni una edición académica de las lenguas originales. Para estudio exegético, trabajo académico o decisiones doctrinales de precisión, conviene compararla con traducciones formales y con el texto hebreo, arameo y griego.

## Contribuir

Las correcciones, observaciones y propuestas son bienvenidas. Consulta [CONTRIBUTING.md](CONTRIBUTING.md).
