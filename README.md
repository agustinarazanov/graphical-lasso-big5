# De la matriz de correlación a una red: Graphical Lasso

Trabajo final de **Enfoque Estadístico del Aprendizaje (EEA) 2026**: una serie de
videos tutoriales sobre el Graphical Lasso, con un caso de aplicación en R.

**Integrantes:** Agustina, Florencia y Keila
**Contacto:** _pendiente_

**Ver el notebook con todos los resultados:** <https://agustinarazanov.github.io/graphical-lasso-big5/graphical_lasso_big5.html>

## Pregunta e hipótesis

Una red de correlaciones parciales estimada con Graphical Lasso, sin ninguna
información sobre los rasgos, ¿recupera la estructura de cinco rasgos del
cuestionario de personalidad *Big Five* (IPIP, 50 ítems)?

- **H1.** Las dependencias directas se concentran dentro de los rasgos: la red
  pone dentro de los rasgos más peso que la matriz de correlación y más que el
  azar.
- **H2.** Una detección de comunidades sobre la red encuentra cinco grupos que
  coinciden con los rasgos (índice de Rand ajustado ≥ 0.80).
- **H3.** El resultado se replica en al menos el 90% de 100 muestras
  independientes.

## Videos

| # | Tema | Link |
|---|------|------|
| 1 | Los datos, y correlación contra correlación parcial | _pendiente_ |
| 2 | Modelos gráficos gaussianos y la matriz de precisión | _pendiente_ |
| 3 | El Graphical Lasso: penalidad L1, camino de λ y elección de λ | _pendiente_ |
| 4 | Caso real: la red de la personalidad | _pendiente_ |

## Contenido del repositorio

- `graphical_lasso_big5.Rmd`: notebook con toda la teoría, las simulaciones y el
  caso real, con el código comentado.
- `cuestionario.csv`: los 50 ítems con nuestra traducción y la clave de ítems
  invertidos. El texto original en inglés se lee de `codebook.txt`, que viene
  con los datos.
- `graphical_lasso_big5.html`: el notebook ya corrido, con todos los resultados
  y gráficos. Se puede ver online en el link de arriba, o bajarlo y abrirlo en el
  navegador.
- `data/`: no se sube al repositorio (ver abajo cómo bajar los datos).

## Cómo reproducirlo

1. Instalar R y RStudio, y los paquetes:

   ```r
   install.packages(c("tidyverse", "glasso", "huge", "qgraph", "bootnet",
                      "igraph", "psych", "lavaan", "patchwork", "countrycode"))
   ```

2. Abrir `graphical_lasso_big5.Rmd` en RStudio. Para explorar, correr los
   bloques uno por uno (o *Run All*). Para generar el HTML con todos los
   resultados, usar **Knit → Knit to HTML**: corre todo desde cero (tarda unos
   minutos por la replicación y el bootstrap).
   La primera vez, el notebook baja solo los datos de Kaggle
   ([Big Five Personality Test](https://www.kaggle.com/datasets/tunguz/big-five-personality-test),
   unos 160 MB) a la carpeta `data/`. Hoy no hace falta cuenta de Kaggle; si en
   algún momento la pide, guardar un token (*Settings → API*) en
   `~/.kaggle/access_token` o en la variable de entorno `KAGGLE_API_TOKEN`.

   Si la descarga falla, bajar el zip a mano desde la página y descomprimirlo en
   `data/`.

## Datos

Más de un millón de respuestas al cuestionario IPIP Big-Five Factor Markers (50
ítems, escala de 1 a 5), recolectadas online por Open Psychometrics entre 2016 y
2018 y publicadas en Kaggle. Después de limpiar (una respuesta por IP, todos los
ítems respondidos, sin respuestas idénticas en los 50 ítems) quedan unas 600 mil
personas. El análisis principal usa una muestra aleatoria de 5000, el tamaño de
un estudio típico; el resto se usa para replicar el análisis en 100 muestras
independientes y para estimar la red con todos los datos.

## Uso de inteligencia artificial

Para este trabajo usamos Claude (Anthropic), un asistente de inteligencia
artificial, como apoyo para buscar el dataset, escribir y revisar el código y
redactar borradores de las explicaciones. Revisamos todo el material y
verificamos los resultados corriendo el código; la interpretación y las
conclusiones son del equipo.

## Referencias

- Friedman, J., Hastie, T. y Tibshirani, R. (2008). Sparse inverse covariance
  estimation with the graphical lasso. *Biostatistics*, 9(3), 432–441.
- Epskamp, S., Borsboom, D. y Fried, E. I. (2018). Estimating psychological
  networks and their accuracy: A tutorial paper. *Behavior Research Methods*, 50,
  195–212.
- Epskamp, S. y Fried, E. I. (2018). A tutorial on regularized partial correlation
  networks. *Psychological Methods*, 23(4), 617–634.
- Hastie, T., Tibshirani, R. y Wainwright, M. (2015). *Statistical Learning with
  Sparsity*, cap. 9. CRC Press.
- Golino, H. F. y Epskamp, S. (2017). Exploratory graph analysis: A new approach
  for estimating the number of dimensions in psychological research. *PLoS ONE*,
  12(6), e0174035.
- Goldberg, L. R. et al. (2006). The International Personality Item Pool and the
  future of public-domain personality measures. *Journal of Research in
  Personality*, 40(1), 84–96.
- Wikipedia: [Graphical lasso](https://en.wikipedia.org/wiki/Graphical_lasso).

La lista completa está al final del notebook.
