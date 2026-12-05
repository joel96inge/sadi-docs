# 3. Cómo se reconoce una glosa

[← Volver al inicio](../README.md)

La pregunta es: **¿en este tramo de video se hizo esta glosa?** Para cada glosa hay una referencia de diccionario
(los videos del Señario de la CAS) y se la compara con tramos de video continuo (noticieros con intérprete).

## Medidas iguales para todas las glosas

Antes cada tramo se medía con un solo número de parecido, que mezclaba todo: no se sabía qué se parecía y qué no, y
cuando algo fallaba aparecía la tentación de tocar umbrales para una glosa. Ahora:

1. **Las mismas medidas para todas las glosas**, una columna por rasgo. Ningún número se fija para una glosa en
   particular.
2. **Los pesos no los pone nadie a mano:** los aprende una regresión logística (línea base) o LightGBM con todas las
   glosas juntas. El modelo dice qué medida importó, y eso se revisa con alguien que sepa LSA.
3. **10 glosas de desarrollo, el resto escondidas.** Si un cambio mejora las de desarrollo y no las escondidas, era
   un ajuste a medida y se descarta.

| Medida | Qué compara |
|---|---|
| Cantidad de manos | una o dos |
| Lugar | en qué zona está la mano (cabeza, mentón, pecho, hombros) |
| Acercamiento | si la mano **va hacia** una zona, aunque no llegue a tocar |
| Dirección del movimiento | de dónde a dónde |
| Forma y ritmo del movimiento | recto, arco, círculo, repetición; rápido o lento |
| Configuración y orientación | forma de la mano y hacia dónde mira la palma |
| Boca | si articula la palabra |
| Cara y cabeza | cejas, párpados, mandíbula, giro |
| DTW | parecido de la trayectoria completa, como una columna más |

## Búsqueda tipo SignMatch

**SignMatch** (Wong, Jang, Momeni, Varol y Zisserman, Oxford VGG, BMVC 2026) guarda cada glosa de diccionario como
**un vector de 512 números** y la busca en video continuo comparando ese vector con el de cada ventana de video. Que
una seña lenta de diccionario quede cerca de la misma seña rápida en un noticiero lo aprende la red, a partir de
miles de tramos anotados.

- Paper: <https://arxiv.org/abs/2609.01886> · código: <https://github.com/ryanwongsa/signmatch>
- Los pesos públicos son de la versión de video y tienen **licencia no comercial**: sirven para investigar.
- Plan: tomar la idea con la captura propia (red sobre los puntos de RTMW, WiLoR y SMIRK) y una referencia por glosa;
  generar pseudo-etiquetas en LSA-T y después sumar horas de LSA de YouTube.

| | Medidas propias | SignMatch |
|---|---|---|
| Qué guarda de la glosa | trayectoria cuadro por cuadro | un vector de 512 |
| Quién decide qué mirar | las medidas, iguales para todas | la red, aprendido |
| Cómo compara | DTW: alinea y estira el tiempo | producto de dos vectores |
| Qué necesita | nada que entrenar, salvo los pesos de las medidas | miles de tramos anotados |

## Cómo se evalúa

Siempre en **glosas no vistas** durante el desarrollo, con AUC: 0,5 es azar y 1 es perfecto. Los números están en
[Resultados](04-resultados.md).
