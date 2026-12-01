# StreamView Analytics · Dashboard en Power BI (EP5)

Proyecto de Visualización de Datos (ADY1104, sección 002V). Integra la limpieza de los datos en Python, un modelo estrella con variables en español y un dashboard interactivo en Power BI para apoyar decisiones de adquisición, promoción e inversión en el catálogo de StreamView.

**Integrantes:** Daniela Zarate · Nayen Roman · Gabriel Toledo

## Estructura

```text
ET-VD-002V-Caso-StreamView-Analytics/
├── data/
│   ├── raw/                         # CSV originales de películas y series
│   └── processed/                   # Salida del notebook: lo que lee Power BI
├── notebooks/
│   └── Limpieza_de_datos_v2_ES.ipynb
├── powerbiTrabajo.pbip              # Abrir con Power BI Desktop
├── StreamView_Analytics_EFT.pptx    # Presentación PPT
├── powerbiTrabajo.Report/           # Páginas y visuales (formato PBIR)
├── powerbiTrabajo.SemanticModel/    # Modelo, consultas y medidas DAX (formato TMDL)
└── README.md
```

## Cómo ejecutarlo

1. **Datos.** Los archivos de `data/processed/` ya vienen generados. Para regenerarlos, ejecutar `notebooks/Limpieza_de_datos_v2_ES.ipynb` (requiere Python 3.9+ con `pandas` y `numpy`).
2. **Ruta del proyecto.** Abrir `powerbiTrabajo.pbip` en Power BI Desktop. En *Transformar datos > Parámetros*, poner en `RutaProyecto` la ruta de esta carpeta, por ejemplo `C:\Users\dani\Documents\ET-VD-002V-Caso-StreamView-Analytics`.
3. **Actualizar.** *Inicio > Actualizar*. Valores esperados sin filtros: 31.991 títulos, puntuación promedio 6,63, ROI agregado 192,4 % y ROI mediano 72,0 %.

## Modelo de datos

| Tabla | Filas | Contenido |
|---|---|---|
| hechos_contenidos | 31.991 | Un registro por título: tipo, año, popularidad, votos, puntuación, presupuesto, ingresos, ROI |
| dim_genero | 28 | Género en español y 17 grupos comparables |
| puente_genero | 66.967 | Relación título ↔ género (muchos a muchos) |
| dim_pais | 148 | 147 países en español y "Sin información" |
| puente_pais | 39.889 | Relación título ↔ país (muchos a muchos) |
| dim_idioma | 83 | Idioma en español y 12 grupos principales |

El diccionario completo de variables está en `data/processed/diccionario_datos.csv`.

**Reglas de calidad aplicadas en el notebook**

- `rating` era idéntica a `vote_average`: se elimina.
- Títulos sin votos: la puntuación queda nula (antes contaba como 0).
- Presupuesto o ingresos menores a USD 10.000: se tratan como dato faltante.
- No se imputa la duración (la fuente no la trae para películas).
- Países y géneros vacíos quedan como "Sin información" y "Sin clasificar".

## Páginas del dashboard

| Página | Pregunta que responde |
|---|---|
| Portada | ¿Para qué sirve el panel? Navegación a cada sección |
| Resumen | ¿Cómo se comparan películas y series? |
| Géneros | ¿Qué géneros dominan y cuáles se valoran mejor? |
| Mercados | ¿De qué países e idiomas viene el contenido? |
| Rentabilidad | ¿Qué películas recuperan su inversión? (solo películas con datos financieros) |
| Explorador | ¿Qué título promocionar? Tabla con buscador y ficha del título seleccionado |

## Limitaciones

- La fuente trae 1.000 películas y cerca de 1.000 series por año: no sirve para medir crecimiento del catálogo.
- Solo el 21,8 % de las películas tiene datos financieros válidos, y ninguna serie.
- Un título con varios géneros o países cuenta en cada uno de ellos.
