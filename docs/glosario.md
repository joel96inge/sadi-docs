# Glosario

[← Volver al inicio](../README.md)

- **LSA**: Lengua de Señas Argentina. Es una lengua propia, con su gramática; no es español hecho con las manos.
- **Glosa**: forma de escribir una seña con una palabra en MAYÚSCULAS (por ejemplo, `HOY`). Es una etiqueta, no una
  traducción.
- **CAS**: Confederación Argentina de Sordos. Publica el *Señario*, el diccionario en video que SADI usa como
  referencia.
- **Referencia**: el video de diccionario de una glosa, contra el que se compara el video nuevo.
- **Tramo**: pedazo de un video continuo (por ejemplo, un noticiero) donde se busca una glosa.
- **LSA-T**: dataset público de noticieros en LSA con subtítulos en español, sin glosas.
- **Configuración, orientación, ubicación, movimiento**: los parámetros con los que se describe una seña: forma de la
  mano, hacia dónde mira la palma, dónde se hace y cómo se mueve.
- **Rasgos no manuales**: lo que hacen la cara y la cabeza (boca, cejas, ojos). En LSA son parte de la gramática.
- **DTW** (*dynamic time warping*): compara dos movimientos alineándolos en el tiempo, aunque uno sea más rápido.
- **AUC**: mide qué tan bien se separan los tramos que sí son una glosa de los que no: 0,5 es azar y 1 es perfecto.
- **Glosas de desarrollo y escondidas**: las de desarrollo se usan para construir; las escondidas, solo para
  verificar que lo construido funciona con glosas que no se vieron.
- **Pseudo-etiqueta**: etiqueta puesta automáticamente (con subtítulos y parecido), útil para entrenar pero menos
  confiable que una anotación hecha por una persona.
