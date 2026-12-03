# Modelo de atenuación para XPS angular: L-cisteína sobre HOPG

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/heidysbi/modelo-atenuacion-xps/blob/main/modelo_atenuacion.ipynb)

Módulo interactivo para evaluar el modelo de atenuación desarrollado en el capítulo de L-cisteína/HOPG de la tesis doctoral (IFIS-Litoral, CONICET–UNL). Permite comparar la dependencia angular medida por XPS (ARXPS) con el modelo, variando sus parámetros.

*Interactive module (Spanish) to evaluate a minimal electron-attenuation model for angle-resolved XPS of L-cysteine on HOPG, testing whether the measured angular dependence is compatible with material intercalated between graphite planes.*

## Qué hace

Al aumentar el ángulo de emisión θ, el cociente (señal)/(C 1s del grafito) crece si el material está, en promedio, más cerca de la superficie que el grafito sondeado. Ese crecimiento puede deberse a material **sobre** el grafito o a material **intercalado** en las primeras capas, pero el material solo intercalado tiene un crecimiento máximo. El módulo calcula ese máximo y lo compara con los cocientes medidos para C no grafítico, S 2p, N 1s y O 1s: un crecimiento mayor indica material sobre el grafito.

**Modelo.** Planos de grafito en `z = k·d` (`d = 0.335 nm`), `n` capas intercaladas en `z = (k+½)·d` y atenuación exponencial `q_i = exp(−d / (λ_i cos θ))`:

```
R(θ) = A · sqrt(q_S) · (1 − q_S^n)/(1 − q_S) · (1 − q_C)
```

`A` no depende del ángulo y se elimina al dividir cada cociente por su valor a 0°. Las longitudes de atenuación `λ` se calculan con la fórmula TPP-2M (Tanuma, Powell y Penn), sin parámetros ajustables.

## Cómo usarlo

1. Haz clic en **Abrir en Colab** (arriba). Para ejecutarlo hace falta una cuenta de Google.
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todo`).
3. El cuaderno tiene cinco secciones:
   1. **El modelo de un vistazo:** esquema interactivo de la trayectoria del electrón y de la atenuación en cada tramo (ángulo θ, número de capas `n`, capa `k`, distancia `d` y longitud de atenuación `λ`).
   2. **Una capa frente a muchas:** crecimiento `R(θ)/R(0°)` para `n = 1` (máximo), `n` intermedio y `n → ∞`, variando `n`, `λ`, θ y `d`.
   3. **Comparación con los datos:** cocientes medidos frente al máximo del modelo, con control del espesor `d_g` de la galería que aloja el material.
   4. **Supuestos y limitaciones.**
   5. **Desarrollo matemático completo** (opcional), con la verificación numérica del ajuste.

También puede ejecutarse en local con `numpy`, `matplotlib` e `ipywidgets`.

## Contenido

| Archivo | Descripción |
|---|---|
| `modelo_atenuacion.ipynb` | Módulo con el modelo, los datos y los controles |
| `LICENSE` | Licencia MIT |

## Alcance y limitaciones

El modelo es deliberadamente mínimo: supone recubrimiento uniforme en cada capa, que la señal solo se atenúa al cruzar los planos de grafito, que `λ` no depende de la dirección de emisión y que no hay material sobre la superficie. Las barras de error de los datos son solo la incertidumbre estadística del ajuste; la variación entre ángulos vecinos es mayor. Sirve para contrastar hipótesis, no para cuantificar la fracción intercalada.

## Cómo citar

Betancourt-Infante, H. S. *Modelo de atenuación para XPS angular de L-cisteína sobre HOPG* (2026). Material suplementario de la tesis doctoral, Universidad Nacional del Litoral. https://github.com/heidysbi/modelo-atenuacion-xps

## Licencia

Código y módulo bajo licencia [MIT](LICENSE): libre para usar, copiar, modificar y redistribuir, con atribución.

## Contacto

Heidy Betancourt-Infante, heidy.betancourt@santafe-conicet.gov.ar
