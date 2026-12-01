# Modelo de atenuación para XPS angular: L-cisteína sobre HOPG

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/heidysbi/modelo-atenuacion-xps/blob/main/modelo_atenuacion.ipynb)

Módulo interactivo para evaluar el modelo de atenuación desarrollado en el capítulo de L-cisteína/HOPG de la tesis doctoral (IFIS-Litoral, CONICET–UNL). Sirve para comparar la dependencia angular medida por XPS (ARXPS) con el modelo, variando sus parámetros.

*Interactive module (Spanish) to evaluate the minimal electron-attenuation model developed for angle-resolved XPS of L-cysteine on HOPG, with material intercalated between graphite planes.*

## Qué hace

Si el material está **entre** los planos del grafito, al aumentar el ángulo de emisión θ el cociente (señal)/(C 1s del grafito) crece solo hasta un máximo. Si crece más, hay material **sobre** el grafito. El módulo calcula ese máximo y lo compara con los cocientes medidos para C no grafítico, S 2p, N 1s y O 1s.

**Modelo.** Planos de grafito en `z = k·d` (`d = 0.335 nm`), `n` capas intercaladas en `z = (k+½)·d` y atenuación exponencial `q_i = exp(−d / (λ_i cos θ))`:

```
R(θ) = A · sqrt(q_S) · (1 − q_S^n)/(1 − q_S) · (1 − q_C)
```

`A` no depende del ángulo y se elimina al dividir cada cociente por su valor a 0°. Las longitudes de atenuación `λ` salen de la fórmula TPP-2M (Tanuma, Powell y Penn), sin parámetros ajustables.

## Cómo usarlo

1. Haz clic en **Abrir en Colab** (arriba).
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todo`).
3. El cuaderno va paso a paso, y cada punto tiene sus propios controles:
   - **Esquema:** ángulo θ, número de capas `n`, capa `k`, distancia `d` y longitud de atenuación `λ`.
   - **Punto 1:** cómo cambia la señal que sobrevive con `λ`, θ y `d`.
   - **Punto 2:** una capa (`n = 1`) frente a muchas (`n → ∞`), con `λ_S`, `λ_C`, θ y `d`.
   - **Punto 3:** la constante `A` desaparece al normalizar a 0°.
   - **Punto 4:** comparación con los datos a 40°, variando el espesor `dg` de la galería que aloja el material.

También puedes correrlo en local con `numpy`, `matplotlib` e `ipywidgets`.

## Contenido

| Archivo | Descripción |
|---|---|
| `modelo_atenuacion.ipynb` | Módulo con el modelo, los datos y los controles |
| `LICENSE` | Licencia MIT |

## Alcance y limitaciones

El modelo es deliberadamente mínimo y se plantea como punto de partida: supone recubrimiento uniforme en cada capa, que solo se atenúa la señal al cruzar los planos de grafito, que `λ` no depende de la dirección de emisión y que no hay adsorbatos en la superficie. Las barras de error de los datos son solo la incertidumbre estadística del ajuste. Sirve para contrastar hipótesis, no para un ajuste cuantitativo.

## Cómo citar

Betancourt, H. *Modelo de atenuación para XPS angular de L-cisteína sobre HOPG* (2026). Material suplementario de la tesis doctoral, Universidad Nacional del Litoral. https://github.com/heidysbi/modelo-atenuacion-xps

## Licencia

Código y módulo bajo licencia [MIT](LICENSE): libre para usar, copiar, modificar y redistribuir, con atribución.

## Contacto

Heidy Betancourt, heidy.betancourt@santafe-conicet.gov.ar
