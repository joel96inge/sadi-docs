# SADI — Sistema Asistido de Denuncias Integral

Investigación para traducir **Lengua de Señas Argentina (LSA)** en tiempo real, con un objetivo concreto:
que una persona sorda pueda hacer una denuncia sin depender de un intermediario.

> **Estado: investigación (diciembre 2026).** SADI todavía **no sirve para denuncias reales** y ningún resultado
> está validado por personas Sordas. Este repositorio es solo documentación: el programa no se publica.

## La idea en una frase

No existe un dataset de LSA lo bastante grande para entrenar un traductor desde cero. Por eso SADI combina modelos
ya entrenados (que ya saben ver cuerpos, manos y caras) con **diccionarios reales de LSA consultados en vivo**: cuando
el sistema no reconoce una seña, busca y compara en vez de inventar, y si no encuentra evidencia responde **"no sé"**.

## Qué se busca exactamente

Dado un video en LSA, decir **de qué segundo a qué segundo se hizo cada seña (glosa)**, con la evidencia que lo
respalda. Afirmar una glosa sin tramo ni evidencia cuenta como error, aunque acierte.

## Documentación

| Documento | Qué explica |
|---|---|
| [1. Problema y enfoque](docs/01-problema-y-enfoque.md) | Por qué es difícil, por qué no se entrena desde cero y las reglas de trabajo |
| [2. Cómo se captura una seña](docs/02-captura.md) | La cadena de modelos que convierte cada cuadro de video en números |
| [3. Cómo se reconoce una glosa](docs/03-reconocimiento.md) | Medidas iguales para todas las glosas, pesos aprendidos y búsqueda tipo SignMatch |
| [4. Resultados y límites](docs/04-resultados.md) | Qué está medido, con qué números, y qué no está probado |
| [5. Fuentes](docs/05-fuentes.md) | Diccionarios, datasets y bibliografía de LSA usados o relevados |
| [Glosario](docs/glosario.md) | Glosa, CAS, LSA-T, DTW, AUC y otros términos |

## Principios

- **No inventar: buscar.** Cada glosa afirmada tiene que poder mostrar de dónde sale.
- **Medir cada pieza por separado** y decir qué prueba y qué no.
- **Nada ajustado a mano para una glosa en particular.** Lo que mejora solo las glosas de desarrollo y no las
  escondidas es ajuste, y se descarta.
- **Derechos:** los videos de diccionarios, los clips y las mallas 3D derivadas no se publican.

## Equipo y contacto

Proyecto de investigación de cinco personas, sin fecha de entrega: la prioridad es entender bien, no mostrar rápido.

Consultas o aportes (especialmente de personas Sordas, intérpretes o investigadores de LSA): abrí un
[issue](../../issues). Más herramientas en <https://joel96inge.github.io>.
