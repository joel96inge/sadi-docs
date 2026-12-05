# 2. Cómo se captura una seña

[← Volver al inicio](../README.md)

La captura convierte cada cuadro de video en **una fila de números** que describe la seña. El video entero queda
como una tabla **tiempo × rasgos**, que es lo que después se compara (ver [Reconocimiento](03-reconocimiento.md)).

## La cadena, cuadro por cuadro

```
video comprimido
  → decodificación en la GPU (NVDEC)
  → 1. YOLOX   ¿dónde hay personas?
  → 2. RTMW    esqueleto 2D de cada persona (133 puntos)
        ├→ recorte de cada mano → 3. WiLoR  (manos en 3D)
        └→ recorte de cada cara → 4. SMIRK  (cara en 3D)
```

Se eligió esta cadena, y no MediaPipe, por precisión, sobre todo en los dedos y en la cara.

| Pieza | Qué hace | Para qué sirve en LSA |
|---|---|---|
| **YOLOX** | Dibuja una caja alrededor de cada persona. Se corre cada algunos cuadros y en el medio se sigue a la persona. | Saber a quién mirar |
| **RTMW** | Marca 133 puntos: hombros, codos, muñecas, dedos y contorno de la cara. | **Ubicación** de la mano respecto del cuerpo y **movimiento** del brazo; dónde recortar manos y cara |
| **WiLoR** | Reconstruye cada mano en 3D. | **Configuración** (forma de la mano) y **orientación** (hacia dónde mira la palma) |
| **SMIRK** | Ajusta un modelo 3D de cara (FLAME). | **Rasgos no manuales**: boca (la palabra "dicha" con los labios), cejas (pregunta sí/no o qué/dónde), gestos |

## Parámetros de la seña y quién los da

Los parámetros son los que usa la descripción fonológica de la LSA (Massone):

| Parámetro | Lo da |
|---|---|
| Configuración (forma de la mano) | WiLoR |
| Orientación (palma) | WiLoR |
| Ubicación | RTMW (+ 3D calculado) |
| Movimiento | RTMW a lo largo del tiempo |
| Rasgos no manuales (boca, cejas) | SMIRK |

## Velocidad

Se optimizó cada pieza comprobando que la salida no cambia (pruebas de igualdad):

- Manos (WiLoR): unas **3,2 veces** más rápido.
- Cara (SMIRK): de 88 a **6 ms** por cuadro.
- Esqueleto (RTMW): de 117 a **53 ms** por cuadro.

## Pendiente

- Ampliar cada pieza con su documentación (paper, entrada, salida, licencia).
- Medir la cadena completa junta.
- Cuerpo 3D completo (SMPL-X): hoy la profundidad se aproxima con el 3D de las manos y la proporción respecto de
  hombros y cara.
