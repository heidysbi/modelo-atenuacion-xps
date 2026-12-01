# Modelo de atenuación para XPS angular: L-cisteína sobre HOPG

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/heidysbi/modelo-atenuacion-xps/blob/main/modelo_atenuacion.ipynb)

Módulo interactivo para evaluar el modelo de atenuación que desarrollé en el capítulo de L-cisteína/HOPG de mi tesis doctoral (IFIS-Litoral, CONICET–UNL). Sirve para comparar la dependencia angular medida por XPS (ARXPS) con el modelo, variando sus parámetros.

*Interactive module (Spanish) to evaluate the minimal electron-attenuation model I developed for angle-resolved XPS of L-cysteine on HOPG, with material intercalated between graphite planes.*

## Qué hace

Si el material está **entre** los planos del grafito, al aumentar el ángulo de emisión θ el cociente (señal)/(C 1s del grafito) crece solo hasta un máximo. Si crece más, hay material **sobre** el grafito. El módulo calcula ese máximo y lo compara con los cocientes que medí para C no grafítico, S 2p, N 1s y O 1s.

**Modelo.** Planos de grafito en `z = k·d` (`d = 0.335 nm`), `n` capas intercaladas en `z = (k+½)·d` y atenuación exponencial `q_i = exp(−d / (λ_i cos θ))`:

```
R(θ) = A · sqrt(q_S) · (1 − q_S^n)/(1 − q_S) · (1 − q_C)
```

`A` no depende del ángulo y se elimina al dividir cada cociente por su valor a 0°. Las longitudes de atenuación `λ` salen de la fórmula TPP-2M (Tanuma, Powell y Penn), sin parámetros ajustables.

## Cómo usarlo

1. Haz clic en **Abrir en Colab** (arriba).
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todo`).
3. En la tercera celda aparecen los controles:
   - `dg`: espesor de la galería que aloja el material (nm). Con `dg = 0.335` el material está entre planos normales.
   - `mostrar_n_inf`: muestra o no el caso de muchas capas.

También puedes correrlo en local con `numpy`, `matplotlib` e `ipywidgets`.

## Contenido

| Archivo | Descripción |
|---|---|
| `modelo_atenuacion.ipynb` | Módulo con el modelo, los datos y los controles |
| `LICENSE` | Licencia MIT |

## Alcance y limitaciones

Planteé el modelo de forma deliberadamente mínima, como punto de partida: supone recubrimiento uniforme en cada capa, que solo se atenúa la señal al cruzar los planos de grafito, que `λ` no depende de la dirección de emisión y que no hay adsorbatos en la superficie. Las barras de error de los datos son solo la incertidumbre estadística del ajuste. Sirve para contrastar hipótesis, no para un ajuste cuantitativo.

## Cómo citar

Betancourt, H. *Modelo de atenuación para XPS angular de L-cisteína sobre HOPG* (2026). Material suplementario de la tesis doctoral, Universidad Nacional del Litoral. https://github.com/heidysbi/modelo-atenuacion-xps

## Licencia

Código y módulo bajo licencia [MIT](LICENSE): libre para usar, copiar, modificar y redistribuir, con atribución.

## Contacto

Heidy Betancourt, heidy.betancourt@santafe-conicet.gov.ar
