# Guía para abrir el dashboard StreamView Analytics (EP5)

Versión del 15-11-2026 · Grupo: Daniela Zarate, Nayen Roman, Gabriel Toledo

Esta carpeta contiene el proyecto completo: datos limpios en español, el notebook de limpieza y el dashboard de Power BI en formato de proyecto (`.pbip`). Siguiendo estos pasos el dashboard queda funcionando en unos 10 minutos.

## 1. Requisitos

- Windows con **Power BI Desktop** actualizado (versión de 2025 o posterior).
- Python solo si quieres regenerar los datos (paso 7). Para ver el dashboard no hace falta.

## 2. Descomprimir

1. Descomprime `Trabajo_Visualizacion_EP5.zip` en una ruta **corta y local**, por ejemplo `C:\StreamView\Trabajo_Visualizacion`.
2. No lo descomprimas dentro de OneDrive, Google Drive ni de una carpeta con una ruta muy larga: Power BI puede fallar al leer los archivos.
3. Si ya tenías una versión anterior, **bórrala primero**. No descomprimas encima.

Debe quedar así:

```
ET-VD-002V-Caso-StreamView-Analytics\
├── data\processed\        ← los CSV que lee Power BI
├── data\raw\              ← los CSV originales
├── notebooks\
├── powerbiTrabajo.pbip    ← ESTE es el archivo que se abre
├── powerbiTrabajo.Report\
├── powerbiTrabajo.SemanticModel\
├── StreamView_Analytics_EFT.pptx
├── GUIA_INSTALACION.md
└── README.md
```

## 3. Abrir el proyecto

1. Haz doble clic en **`powerbiTrabajo.pbip`** (no en otro archivo).
2. Si Power BI pregunta por el formato de proyecto o muestra un aviso de *características en versión preliminar*: *Archivo > Opciones y configuración > Opciones > Características en versión preliminar* y activa **"Proyecto de Power BI (.pbip)"**, **"Almacenar el modelo semántico con formato TMDL"** y **"Almacenar informes con formato PBIR"**. Reinicia Power BI y vuelve a abrir el `.pbip`.
3. Es normal que al abrir los visuales salgan vacíos o con error: todavía no sabe dónde están los datos en tu computador.

## 4. Indicar dónde están los datos (paso obligatorio)

1. *Inicio > Transformar datos > Editar parámetros*.
2. En **RutaProyecto** escribe la ruta de la carpeta donde descomprimiste, **sin barra al final**. Ejemplo: `C:\StreamView\ET-VD-002V-Caso-StreamView-Analytics`
3. Acepta y, si aparece, presiona **Aplicar cambios**.

Tip: para copiar la ruta exacta, abre la carpeta en el Explorador de Windows, haz clic en la barra de direcciones y copia.

## 5. Actualizar y comprobar

1. *Inicio > Actualizar*.
2. Revisa que estos valores aparezcan **sin filtros** (botón *Limpiar filtro*):

| Página | Qué revisar | Valor esperado |
|---|---|---|
| Resumen | Total Títulos | 31.991 |
| Resumen | Puntuación Promedio | 6,63 (películas 6,31 · series 7,02) |
| Resumen | Votos Promedio por Título | 413 |
| Resumen | % Sin Votos | 14,3 % |
| Rentabilidad | Películas con Finanzas | 3.492 |
| Rentabilidad | ROI Agregado | 192,4 % |

Si los valores coinciden, el dashboard está bien instalado.

## 6. Qué tiene cada página

| Página | Para qué sirve |
|---|---|
| Portada | Propósito del panel y botones para ir a cada sección |
| Resumen | Compara películas y series: puntuación, votos, sin votos, evolución por año (elige la métrica en el selector) |
| Géneros | Géneros con más títulos (Top N ajustable), mejor valorados y popularidad frente a puntuación |
| Mercados | Top 10 países, títulos por idioma y detalle por país |
| Rentabilidad | Solo películas con presupuesto e ingresos válidos: ROI, rentables, presupuesto frente a ingresos |
| Explorador | Buscador de títulos. **Haz clic en un título de la tabla** y la ficha de la derecha muestra su puntuación frente a su tipo y géneros, sus países y su sinopsis |

La página "Parámetros (oculta)" no se muestra al presentar; contiene los parámetros del modelo. No la borres.

## 7. (Opcional) Regenerar los datos

Solo si cambian las reglas de limpieza:

1. Abre `notebooks\Limpieza_de_datos_v2_ES.ipynb` en Jupyter, VS Code o Google Colab (en Colab, sube los dos CSV de `data\raw` y ajusta `RUTA_ENTRADA`).
2. Ejecuta todas las celdas. Al final deben aparecer 8 archivos en `data\processed`, sin categorías "sin traducir".
3. En Power BI: *Actualizar*.

## 8. Problemas frecuentes

| Problema | Solución |
|---|---|
| "No se encuentra el archivo…" o "DataSource.NotFound" al actualizar | La ruta del paso 4 está mal. Revísala: debe ser la carpeta que contiene `data`, sin barra final |
| Los decimales salen raros (6.38 aparece como 638) | No debería pasar: las consultas leen los CSV con formato en-US. Si ocurre, avisa al grupo |
| Error al abrir el `.pbip` sobre el formato | Activa las opciones del paso 3.2 y reinicia Power BI |
| Error sobre la caché o el modelo al abrir | Cierra Power BI, borra la carpeta `powerbiTrabajo.SemanticModel\.pbi` y vuelve a abrir |
| Un visual muestra "No se puede mostrar" | Haz *Actualizar*. Si sigue, toma una captura y envíala al grupo |
| Los cambios de otro compañero no aparecen | Cierra Power BI **sin guardar**, borra tu carpeta, descomprime la versión nueva y repite los pasos 3 a 5 |

## 9. Cómo trabajar en equipo sin perder cambios

- **Una sola persona edita el dashboard a la vez.** Las demás solo lo abren para revisar o sacar capturas, y cierran **sin guardar**.
- Quien edite guarda con *Archivo > Guardar* (se mantiene como `.pbip`), cierra Power BI, comprime la carpeta completa y la comparte con un nombre que tenga fecha y hora, por ejemplo `Trabajo_Visualizacion_EP5_16-11_2130.zip`.
- Al guardar, Power BI puede renombrar algunos archivos internos (por ejemplo `fact_contenidos.tmdl` pasa a `hechos_contenidos.tmdl`). Es normal.
- No muevas ni renombres archivos dentro de `powerbiTrabajo.Report` ni de `powerbiTrabajo.SemanticModel`.

## 10. Capturas para el informe

El informe ejecutivo necesita una captura por página (Figuras 1 a 6, sección 8). Para cada una:

1. Presiona *Limpiar filtro* para que la página muestre el catálogo completo.
2. En el Explorador, selecciona antes un título para que la ficha aparezca completa.
3. *Vista > Ajustar a la página* y toma la captura con *Recortes* (Windows + Shift + S).
