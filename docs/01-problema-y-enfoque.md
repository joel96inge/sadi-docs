# 1. Problema y enfoque

[← Volver al inicio](../README.md)

## Por qué es difícil

1. **Una denuncia es LSA continua, no señas sueltas.** Las señas se encadenan, una "contagia" a la siguiente
   (coarticulación) y la expresión de la cara forma parte de la gramática. Clasificar señas aisladas no alcanza.
2. **No existe el dataset necesario.** Lo público para LSA son colecciones chicas de señas aisladas (por ejemplo,
   LSA64: 64 señas) o video continuo con subtítulos en español pero sin glosas (LSA-T). Ver [Fuentes](05-fuentes.md).
3. **Nadie seña en un laboratorio.** Luz mala, cámara de celular, encuadre torcido. El sistema tiene que trabajar
   con lo que llega.

## El enfoque: componer y consultar, no entrenar desde cero

- **Modelos ya entrenados hacen el trabajo pesado.** Hay modelos públicos que ya saben encontrar personas, el
  esqueleto, las manos en 3D y la cara. Ninguno sabe LSA, y eso no se les enseña reentrenándolos.
- **El conocimiento de LSA vive en datos consultables.** Cada glosa de diccionario se guarda como referencia. Para
  reconocer un tramo de video se lo compara con esas referencias. Sumar una seña es sumar una fila, no reentrenar.
- **Lo que se aprende es chico.** Por ejemplo, cuánto pesa cada medida al decidir si un tramo es o no una glosa
  (ver [Reconocimiento](03-reconocimiento.md)).
- **Personas Sordas en el circuito.** Un diccionario muestra la seña "de libro". Solo la validación con personas
  Sordas puede decir si el resultado sirve. Todavía no se hizo.

## Reglas de trabajo

1. **No resolver algo solo para terminar.** Antes de construir una pieza se busca si ya existe algo mejor (papers,
   repositorios, notaciones) y se anota por qué se elige lo que se elige.
2. **Medir cada pieza por separado**, contra algo que se sabe verdadero, antes de juntarla con el resto.
3. **Calidad antes que cantidad.** Diez glosas de desarrollo estudiadas a fondo; el resto queda escondido para
   verificar que lo aprendido sirve en glosas no vistas.
4. **Probar sin hacer trampa.** Los subtítulos del noticiero sirven para armar ejemplos, nunca para responder. Se
   evalúa con material que no se usó para construir.

## Qué no es

- No es un producto: ninguna salida de SADI se usa en una denuncia real.
- No es entrenar un modelo de lenguaje gigante: no hace falta ni hay con qué.
- La traducción de lengua de señas sin glosas es un problema abierto en el mundo. El resultado esperado es
  **aprender y publicar hallazgos**, no resolver la LSA completa.
