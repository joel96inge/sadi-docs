# 4. Resultados y límites

[← Volver al inicio](../README.md)

*Actualizado: diciembre de 2026.* Los números de reconocimiento son **AUC en glosas no vistas** (0,5 = azar,
1 = perfecto). Cada número dice qué prueba y qué no.

## Qué está hecho y medido

| Pieza | Resultado |
|---|---|
| Captura del Señario de la CAS | 519 de 520 glosas capturadas (falta una, sin video público) |
| Captura más rápida | manos ~3,2×, cara 88 → 6 ms, esqueleto 117 → 53 ms por cuadro, con la misma salida |
| Medidas + aprendizaje (3.801 tramos) | DTW 0,639 · regresión logística 0,638 · LightGBM 0,587 |
| SignMatch (video, sin reentrenar) | 0,706 solo · 0,718 combinado con regresión logística |
| Embedding propio | **no generaliza** (≈ 0,52, azar): aprendió a la intérprete del diccionario, no la seña |
| Boca + subtítulos (meses) | boca 0,67 · mano 0,70 · juntas 0,75 |
| Descripción automática al estilo Massone | todavía falla (por ejemplo, ve dos manos de más) |
| Horas de LSA en YouTube | ~341 h utilizables y ~423 h por filtrar |

## Qué NO está probado

- **Reconocer bien a otra persona.** Ninguna medida sola pasa de ~0,72 de AUC en glosas no vistas: es señal, pero
  lejos de servir para traducir.
- **Validación con personas Sordas.** Ninguna ficha, descripción ni resultado fue revisado todavía por una persona
  Sorda.
- **Uso real.** Nada de esto se probó con una denuncia ni con video grabado fuera de noticieros y diccionarios.

## Próximos pasos

1. Repetir el embedding propio con la referencia correcta del diccionario y reentrenar.
2. Capturar más tramos de noticiero para tener más ejemplos por glosa.
3. Entrenar una red tipo SignMatch sobre la captura propia.
