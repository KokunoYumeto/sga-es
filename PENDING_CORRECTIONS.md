# Correcciones pendientes

Lo que la próxima construcción de las ediciones en español debe llevar. No se construye ni se publica nada solo por
estas entradas. Para cada una: lo que dice el impreso (leído en el escaneo), lo que dicen nuestros textos y lo que hay
que llevar, y dónde.

## SGA 4, XVI 2.2: la hipótesis «localmente constante» que el impreso omite

- **El impreso.** SGA 4, tomo 3 (Lecture Notes in Mathematics 305, 1973), exposición XVI (M. Artin), corolario 2.2,
  p. 214, leído en el escaneo a 300 ppp: «Soit F un faisceau d'ensembles (resp. de ind-L-groupes, resp. abélien de
  L-torsion) constructible sur X», con la conclusión de que los R^q f_*(F) son localmente constantes. El teorema 2.1, del
  que se deduce, supone F constructible y localmente constante; sin esa hipótesis el enunciado es falso (para f la
  identidad de la recta afín y F = i_*(Z/ℓ), con i la inclusión del origen, R^0 f_*(F) = F no es localmente constante).
- **Nuestros textos.** El francés y el inglés la restablecen en los libros de lectura del 29 de noviembre de 2026
  (sga-fr y sga-en, elemento OM-SOL-0863). El SGA 4 en español, tomo III (versión r27, `units/16/16_ES.tex` en
  `SGA4_TOMO_III_ES_fuentes.zip`), dice todavía «constructible sobre $X$».
- **Qué llevar.** En la edición corregida, como las demás erratas del impreso: `constructible sobre $X$` →
  `constructible\sisi{}{ y localmente constante} sobre $X$` (o la forma que use la construcción); la diplomática
  conserva el impreso.

## SGA 1, XIII 2.11: la hipótesis añadida debe enunciarse con las ramas

- **El impreso.** SGA 1, exposición XIII (Mme M. Raynaud, según notas de A. Grothendieck), Lecture Notes in
  Mathematics 224 (1971), lema 2.11, pp. 391–392, leído en el escaneo; la reedición de 2003 (Documents Mathématiques 3,
  SMF; arXiv math/0206203v2, nuestra fuente francesa) tiene el mismo enunciado, sin nota. Solo pide que la proyección
  z₁ de y₁ sea una generalización de la proyección z₂ de y₂.
- **Nuestro texto.** `sources/SGA1/units/XIII2g.tex`: la rama corregida (fuera de `orig`) añade «elijamos además un
  morfismo de especialización $y_1\to y_2$ compatible con ella y supongamos que $z_1$ y $z_2$ pertenecen a los mismos
  componentes irreducibles de~$D$». La adición es nuestra, no de la reedición.
- **Por qué hace falta una hipótesis, y cuál.** Sin ella el lema es falso: sobre S = Spec C, con X = P¹ × P¹, D las
  cuatro rectas x = 0, x = ∞, y = 0, y = ∞, U = G_m², y₁ sobre el punto genérico de x = 0 e y₂ en la esquina (0, 0), en
  el cociente de π₁(U) dado por el revestimiento de Kummer (u, v) ↦ (u^ℓ, v^ℓ) la inercia en y₁ es μ_ℓ × 1 y la inercia
  en y₂ es μ_ℓ × μ_ℓ, y el grupo es abeliano. Lo que la demostración necesita es que toda rama de D en y₂ (toda
  componente irreducible de D en el localizado estricto de X en y₂) pase por el punto definido por y₁; entonces los
  grupos locales moderados se corresponden factor a factor (5.6) y π′ es sobreyectivo. Cuando las componentes de D son
  regulares en z₂, esto dice que las mismas componentes irreducibles de D contienen a z₁ y z₂, que es nuestra frase; pero
  SGA 1 define los cruzamientos normales localmente para la topología étale (XIII 2.1), de modo que una componente puede
  cortarse a sí misma en z₂, y entonces nuestra frase no basta. SGA 1 usa el lema una vez, en la demostración de 2.12,
  para curvas, donde por cada punto pasa una sola rama; sus resultados no cambian.
- **Qué llevar.** En la rama corregida: «... elijamos además un morfismo de especialización $y_1\to y_2$ compatible con
  ella y supongamos que toda rama de~$D$ en $y_2$ pasa por el punto definido por $y_1$.», con una nota como la de la
  edición inglesa (sga-en, `PENDING_CORRECTIONS.md`): la hipótesis es nuestra, qué es una rama, el contraejemplo y su
  uso en 2.12.
- **Comprobado.** Señalado por GPT-6 Astra (OpenAI), modo Pro de ChatGPT, al escribir el tomo I.A de la serie
  Grothendieck (diciembre de 2026). Comprobado el 16 de diciembre de 2026 por Claude Opus 5.5 (Anthropic), esfuerzo
  máximo: el impreso en el escaneo, la fuente arXiv v2, la definición XIII 2.1, el contraejemplo a mano y nuestros
  textos inglés y español. Ningún experto humano lo ha comprobado.

## SGA 4, XII 6.5: nada pendiente aquí

Las seis erratas del impreso en XII 6.5 (tomo 3, pp. 103–105) ya están corregidas en el tomo III en español (r27,
`\sisi`).
