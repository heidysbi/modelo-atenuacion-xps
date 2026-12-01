# Modelo de atenuación para XPS angular: L-cisteína sobre HOPG

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/heidysbi/modelo-atenuacion-xps/blob/main/modelo_atenuacion.ipynb)

Cuaderno interactivo que acompaña al capítulo de L-cisteína/HOPG de la tesis doctoral de Heidy Betancourt (IFIS-Litoral, CONICET–UNL). Permite comparar la dependencia angular medida por XPS (ARXPS) con un modelo mínimo de atenuación para material intercalado entre los planos del grafito.

*Interactive notebook (Spanish) comparing angle-resolved XPS intensity ratios of L-cysteine on HOPG with a minimal electron-attenuation model for material intercalated between graphite planes.*

## Qué hace

Si el material está **entre** los planos del grafito, al aumentar el ángulo de emisión θ el cociente (señal)/(C 1s del grafito) crece solo hasta un máximo. Si crece más, hay material **sobre** el grafito. El cuaderno calcula ese máximo y lo compara con los cocientes medidos para C no grafítico, S 2p, N 1s y O 1s.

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
| `modelo_atenuacion.ipynb` | Cuaderno con el modelo, los datos y los controles |
| `LICENSE` | Licencia MIT |

## Alcance y limitaciones

El modelo es deliberadamente mínimo: supone recubrimiento uniforme en cada capa, que solo se atenúa la señal al cruzar los planos de grafito, que `λ` no depende de la dirección de emisión y que no hay adsorbatos en la superficie. Las barras de error de los datos son solo la incertidumbre estadística del ajuste. Es un punto de partida para contrastar hipótesis, no un ajuste cuantitativo.

## Cómo citar

Betancourt, H. *Modelo de atenuación para XPS angular de L-cisteína sobre HOPG* (2026). Material suplementario de la tesis doctoral, Universidad Nacional del Litoral. https://github.com/heidysbi/modelo-atenuacion-xps

## Licencia

Código y cuaderno bajo licencia [MIT](LICENSE): libre para usar, copiar, modificar y redistribuir, con atribución.

## Contacto

Heidy Betancourt: heidy.betancourt@santafe-conicet.gov.ar
