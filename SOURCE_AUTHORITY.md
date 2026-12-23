# Fuentes y alcance de la traducción

La versión `2026-11-15-r24` reconstruye los trece libros desde la copia más reciente de cada fuente, comparando
fechas, revisiones y recibos:

- SGA 1, SGA 5 y SGA 7 (tomos I y II): las fuentes de este repositorio (`sources/`), con las correcciones de octubre y
  noviembre de 2026.
- SGA 2 y SGA 6: los pases de trabajo de Codex de agosto y septiembre de 2026 (los fragmentos de SGA 6 recibieron
  correcciones hasta el 8 de septiembre).
- SGA 3, tomos I–III: la versión del texto de 1970 del 10 de noviembre de 2026.
- SGA 4, tomos I–III: los pases de trabajo del 24 y 25 de agosto de 2026 (terminología unificada), posteriores a los
  ZIP de fuentes del 21 de agosto.
- SGA 4½: el ZIP de fuentes completas, que incluye la corrección aceptada del 5 de septiembre de 2026.

Las fuentes de cada libro, tal como se compusieron, están en los ZIP `*_ES_fuentes.zip` de la publicación.
Las versiones anteriores: `2026-08-27-r19` (la primera edición acumulada completa), `2026-09-23-r20` (nueva edición de
SGA 4½), `2026-11-10-r21` (SGA 1 y SGA 7 desde este repositorio) y `2026-11-12-r22` (quinta ronda de correcciones de
SGA 7).

## SGA 1: versión 2026-12-23-r33

El texto se ha llevado, palabra por palabra y fórmula por fórmula, al impreso de 1971 (Lecture Notes in Mathematics 224), leído en sus
imágenes. Todas las fórmulas y las referencias son las del francés, que procede de la edición LaTeX de los voluntarios del proyecto dirigido
por Bas Edixhoven (arXiv math/0206203); lo que esa edición añadió en 2003 no se recoge. Un solo archivo,
[`sources/SGA1/SGA1_ES_maestro_anotado.tex`](sources/SGA1/SGA1_ES_maestro_anotado.tex), da los tres libros. Las fuentes anteriores (`sga1_es.tex`
y `units/`) quedan en el historial de git y en el ZIP de la versión r27.

## SGA 4: versión 2026-12-22-r31, revisada el 23 de diciembre de 2026

Los tres tomos en un libro, en tres formas que salen de un mismo archivo, [sources/SGA4/SGA4_ES_maestro_anotado.tex](sources/SGA4/README.md).
El texto procede del punto de control 23 (28 de noviembre de 2026) de la ejecución que construye los lectores españoles, llevado a
la edición francesa del 23 de diciembre de 2026 (sga-fr, `v2026-12-22-sga4`): las fórmulas, las referencias y las correcciones son las
de esa edición, comparadas una por una, y el tono de los autores se devolvió junto al francés. Los pasajes que la edición LaTeX de
Fabrice Orgogozo añade al texto principal no figuran. Las fuentes de los tres libros están también en `SGA4_ES_fuentes.zip`, y la lista
de correcciones como tabla en `SGA4_ES_registros.zip`. Sustituye a los tres tomos de r27 y a los libros de r30; el lector acumulado de
r29 lleva todavía el texto de r27.

## Versión 2026-12-22-r29

SGA 5 y SGA 7 se publican en la forma de los lectores: el español comparado con el francés corregido, en tres formas
generadas de un mismo maestro anotado; SGA 7 reúne sus dos tomos en un libro. Proceden del punto de control 23 (28 de
noviembre de 2026) de la ejecución que construye los lectores españoles; lo único añadido es el apéndice editorial con el
glosario de la traducción (22 de diciembre de 2026). Las fuentes son `SGA5_ES_fuentes.zip` y `SGA7_ES_fuentes.zip` de la
publicación; `sources/SGA5`, `sources/SGA7I` y `sources/SGA7II` conservan el texto anterior, de noviembre. El lector
acumulado de r29 lleva estos dos textos de lectura y los demás libros como en r28.

## Versión 2026-12-02-r28

SGA 4½ se publica en la forma de los lectores: el texto español comparado sección por sección con el francés corregido
de los lectores franceses de SGA 4½ (el francés cotejado página por página con el impreso), con cada una de sus 5.368
decisiones trasladada o descartada con su motivo, en tres formas generadas de un mismo maestro anotado: texto de
lectura, edición diplomática y edición corregida con aparato. Procede del punto de control 23 (28 de noviembre de 2026)
de la ejecución que construye los lectores españoles; las fuentes están en `SGA4_MEDIO_ES_fuentes.zip` y los
registros (cada decisión, cada cambio y su fuente, las compilaciones) en `SGA4_MEDIO_ES_registros.zip` de la
publicación. Sustituye a los libros de SGA 4½ de r24. El lector acumulado de r28 lleva este SGA 4½ (su texto de
lectura) y los demás libros como en r27.

## Versión 2026-11-30-r27

SGA 1, SGA 2 y los tres tomos de SGA 4 se publican de nuevo sin las notas ni las adiciones de los editores de las
reediciones de las que se tradujeron; las correcciones de esas reediciones se conservan:

- SGA 1: las fuentes de este repositorio (`sources/SGA1`), sin las observaciones añadidas en 2003 por Michel Raynaud.
- SGA 2: el pase de trabajo de Codex de agosto de 2026, sin las notas del editor de la reedición de Yves Laszlo (2005);
  en tres lugares, el texto de 1968. Su ZIP de fuentes ya no incluye la fuente LaTeX francesa de esa reedición.
- SGA 4, tomos I–III: las fuentes de r24, sin las notas del editor (N. del E.) de la edición LaTeX de Fabrice Orgogozo.
  El ZIP de fuentes del tomo II incluye ahora los 96 fragmentos de texto, que faltaban en el de r24.

El lector acumulado de r27 reúne esos libros, SGA 3 en el texto de 1970 (r26) y los demás libros sin cambios.

## Alcance de SGA 3

Desde la versión 2026-11-26-r26, SGA 3 se publica en una sola edición: el texto de 1970 del impreso, en sus tres tomos
(exposiciones I–VII_B, VIII–XVIII y XIX–XXVI); sus páginas preliminares dicen qué texto se sigue y cómo se hizo la
traducción. La reedición de 2011 de P. Gille y P. Polo no forma parte de esta edición (en r24, sus adiciones figuraban
como notas que la nombraban).

## Revisión r19

La versión r19 aplicó 1.606 correcciones aceptadas y unificó la terminología de geometría algebraica según textos
matemáticos escritos en español. Los avisos históricos de copyright se conservan como procedencia; los derechos se
indican en [RIGHTS_NOTICE.md](RIGHTS_NOTICE.md).

## SGA 5

Desde el 12 de noviembre de 2026, las fuentes de SGA 5 están en [sources/SGA5](sources/SGA5/README.md): las unidades
comunes (`SGA5_ES_WORKPASS/units`) y las dos ramas, corregida (`materialized/current`) y diplomática
(`materialized/original`), con sus documentos principales. Son la fuente de referencia de SGA 5: más recientes que el
archivo 05 de las versiones r20-r22, que solo contenía las unidades propias de cada rama. Llevan las correcciones del
cotejo página por página del texto francés con el impreso que afectan al sentido o a las matemáticas, en la rama que
corresponde a cada capa del francés.
