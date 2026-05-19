# Modelo Bayesiano Electoral Colombia 2026

Proyecto final — Estadística Bayesiana  
Universidad Santo Tomás, Facultad de Estadística  
**Autores:** Kevin Chaparro · Valentina Muñoz · Margarita Triana

---

## Descripción

Modelo probabilístico bayesiano para estimar la distribución de votos en las elecciones presidenciales de Colombia 2026, utilizando encuestas de intención de voto de las principales firmas encuestadoras del país.

El modelo implementa:
- **Dirichlet-Multinomial** para primera vuelta (4 candidatos)
- **Beta-Binomial** para escenarios de segunda vuelta
- Actualización bayesiana secuencial con separación formal prior/likelihood
- Sistema de ponderación calibrado con metodología de La Silla Vacía
- Backtesting con datos reales de elecciones 2022

---

## Resultados principales

| Escenario | Resultado |
|---|---|
| Cepeda clasifica 1° | 88.7% de probabilidad |
| Segunda vuelta más probable | Cepeda vs De la Espriella (87.5%) |
| Cepeda gana vs De la Espriella | 55.8% (IC 95%: [39.7%, 62.0%]) |
| Cepeda gana vs Valencia | 48.4% (IC 95%: [38.3%, 61.1%]) |
| Error backtesting 2ª vuelta 2022 | **0.7 pp** |

---

## Estructura del repositorio

```
proyecto-electoral-bayesiano/
├── data/
│   ├── Bayesiana-base.xlsx        # Encuestas 2026 (primera y segunda vuelta)
│   └── 2022-Presidencia.xlsx      # Datos históricos para backtesting
├── notebooks/
│   ├── Modelo Bayesiano Electoral Colombia 2026.Rmd   # Código fuente
│   └── Modelo-Bayesiano-Electoral-Colombia-2026.html  # Informe renderizado
├── requirements.txt
└── README.md
```

---

## Metodología

### Modelo estadístico

**Primera vuelta — Dirichlet-Multinomial:**

$$\boldsymbol{\pi} \sim \text{Dirichlet}(\boldsymbol{\alpha}_0) \quad \Rightarrow \quad \boldsymbol{\pi} \mid \mathbf{x} \sim \text{Dirichlet}(\boldsymbol{\alpha}_0 + \mathbf{x})$$

**Segunda vuelta — Beta-Binomial:**

$$\pi \sim \text{Beta}(\alpha, \beta) \quad \Rightarrow \quad \pi \mid x \sim \text{Beta}(\alpha + x, \; \beta + n - x)$$

### Sistema de ponderación

Calibrado con la metodología del ponderador de La Silla Vacía (2026):

$$w_i = e^{-\lambda \cdot \Delta t_i} \times q_i^{\text{firma}} \times q_i^{\text{modo}}$$

- **λ = ln(2)/14 ≈ 0.0495** (vida media 14 días)
- **Tope muestral:** n_max = 3,500
- **Corrección por correlación intraclase:** √n como aproximación del tamaño efectivo

### Encuestadoras incluidas

| Encuestadora | Peso calidad (2026) |
|---|---|
| GAD3 | 0.62 |
| AtlasIntel | 0.59 |
| CNC | 0.58 |
| Invamer | 0.53 |
| Guarumo | 0.51 |

---

## Reproducibilidad

```r
# Instalar dependencias
install.packages(c("tidyverse", "readxl", "gtools", "ggdist", "scales"))

# Abrir y ejecutar
# notebooks/Modelo Bayesiano Electoral Colombia 2026.Rmd
```

---

## Informe completo

El informe renderizado está disponible en:  
🔗 [Ver informe](https://keving47.github.io/modelo-electoral-bayesiano-2026/notebooks/Modelo-Bayesiano-Electoral-Colombia-2026.html)

---

## Referencias

- Gelman et al. (2013). *Bayesian Data Analysis* (3rd ed.). CRC Press.
- La Silla Vacía (2026). *Ponderador de encuestas electorales*.
- La Silla Vacía (2022). *Ranking de encuestadoras*.
- Registraduría Nacional (2022). *Resultados elecciones presidenciales*.
- Kish, L. (1965). *Survey Sampling*. Wiley.
