# Modelo de atenuación para XPS angular: L-cisteína sobre HOPG

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/heidysbi/modelo-atenuacion-xps/blob/main/modelo_atenuacion.ipynb)
![Licencia MIT](https://img.shields.io/badge/licencia-MIT-green.svg)
![Python](https://img.shields.io/badge/python-3-blue.svg)

> **¿La L-cisteína depositada sobre grafito se intercala entre sus planos o queda en la superficie?**
> Este módulo interactivo compara la dependencia angular medida por XPS con un modelo mínimo de atenuación y responde cuánto puede crecer la señal si el material está *dentro* del grafito.

*Interactive module (Spanish) for angle-resolved XPS of L-cysteine on HOPG: it tests whether the measured angular dependence is compatible with material intercalated between graphite planes.*

<p align="center">
  <img src="esquema.png" width="720" alt="Esquema del modelo: planos de grafito, capas intercaladas y trayectoria del electrón emitido a un ángulo θ">
</p>

## La idea en tres líneas

1. Al inclinar la muestra (ángulo de emisión θ), XPS mira más cerca de la superficie y el grafito profundo pesa menos.
2. Por eso el cociente **(señal del material)/(C 1s del grafito)** crece si el material está cerca de la superficie, **tanto si está intercalado como si está encima**.
3. Pero el material solo intercalado tiene un **crecimiento máximo**. Si el dato lo supera, hay material **sobre** el grafito.

## Resultado principal

Crecimiento del cociente a 40° respecto de 0°, comparado con el máximo que permite material solo intercalado:

| Señal | Medido | Máximo (intercalado) | ¿Lo supera? |
|:--|:--:|:--:|:--:|
| C no grafítico | 1.67 ± 0.13 | 1.27 | sí (~3σ) |
| N 1s | 1.53 ± 0.08 | 1.26 | sí (~3.5σ) |
| O 1s | 1.79 ± 0.03 | 1.26 | sí (incluye O adventicio) |
| S 2p | 1.01 ± 0.02 | 1.27 | no crece |

Las incertidumbres son solo estadísticas; la variación entre ángulos vecinos es mayor, por lo que la significancia real es menor que la indicada.

## Cómo usarlo

1. Haz clic en **Abrir en Colab** (arriba). Para ejecutarlo hace falta una cuenta de Google.
2. `Entorno de ejecución → Ejecutar todo`.
3. Mueve los controles de cada sección: los gráficos se actualizan al soltarlos.

También puede ejecutarse en local con `numpy`, `matplotlib` e `ipywidgets`.

## Qué hay en el cuaderno

| Sección | Qué muestra | Controles |
|:--|:--|:--|
| 1. El modelo de un vistazo | Trayectoria del electrón y atenuación en cada tramo (√q en el medio espaciado, q en cada espaciado completo) | θ, `n`, `k`, `d`, `λ` |
| 2. Una capa frente a muchas | Crecimiento `R(θ)/R(0°)` para `n = 1` (máximo), `n` intermedio y `n → ∞` | `n`, `λ`, θ, `d` |
| 3. Comparación con los datos | Cocientes medidos frente al máximo del modelo, con galería expandida | `d_g` |
| 4. Supuestos y limitaciones | Qué supone el modelo y qué no puede decir | — |
| 5. Desarrollo matemático *(opcional)* | Derivación paso a paso, ejemplo numérico y verificación del ajuste | — |

## El modelo

Planos de grafito en $z = kd$ ($d = 0.335$ nm) y $n$ capas intercaladas en $z = (k+\tfrac12)\,d$. Cada espaciado $d$ que atraviesa un electrón conserva la fracción $q_i = e^{-d/(\lambda_i\cos\theta)}$, y sumando capas y planos:

$$
R(\theta) = A\,\sqrt{q_S}\,\frac{1-q_S^{\,n}}{1-q_S}\,(1-q_C)
$$

$A$ no depende del ángulo y se elimina al normalizar cada cociente a su valor a 0°. Las longitudes de atenuación $\lambda$ se calculan con TPP-2M (Tanuma, Powell y Penn), **sin parámetros ajustables**.

**Supuestos:** recubrimiento uniforme en cada capa; solo los planos de grafito atenúan; $\lambda$ independiente de la dirección; sin material sobre la superficie. El modelo sirve para **contrastar hipótesis**, no para cuantificar la fracción intercalada.

## Contenido del repositorio

| Archivo | Descripción |
|:--|:--|
| `modelo_atenuacion.ipynb` | Módulo con el modelo, los datos y los controles |
| `esquema.png` | Esquema del modelo (imagen de este README) |
| `LICENSE` | Licencia MIT |

## Cómo citar

Betancourt-Infante, H. S. *Modelo de atenuación para XPS angular de L-cisteína sobre HOPG* (2026). Material suplementario de la tesis doctoral, Universidad Nacional del Litoral. https://github.com/heidysbi/modelo-atenuacion-xps

```bibtex
@misc{BetancourtInfante_modeloXPS,
  author       = {Betancourt-Infante, Heidy S.},
  title        = {Modelo de atenuación para {XPS} angular de L-cisteína sobre {HOPG}},
  year         = {2026},
  howpublished = {\url{https://github.com/heidysbi/modelo-atenuacion-xps}},
  note         = {Módulo interactivo (Jupyter/Colab), material suplementario de la tesis doctoral}
}
```

## Licencia

Código y módulo bajo licencia [MIT](LICENSE): libre para usar, copiar, modificar y redistribuir, con atribución.

## Contacto

Heidy Betancourt-Infante · IFIS-Litoral (CONICET–UNL) · heidy.betancourt@santafe-conicet.gov.ar
