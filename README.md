# COMPASS · Microestrategias de decisión

Trabajo semestral de Machine Learning y Business Intelligence, Departamento de Ingeniería Industrial, Universidad de Concepción (2026).

**Integrantes** · Gustavo Ignacio Lara Urrutia y Catalina Andrea Alcayaga Pavez

**Profesores** · PhD Juan Carlos Caro Seguel y PhD Sebastián Rodríguez

COMPASS es una simulación gamificada de decisiones de gestión en salud. El participante asume la dirección de un CESFAM y, en cada nodo de decisión, elige entre tres alternativas (A/B/C) frente a distintos personajes. Mientras decide, la plataforma registra automáticamente el movimiento del cursor sobre las alternativas.

Este repositorio se enfoca en los **datos de proceso**: lo que ocurre *antes* del clic (permanencia, cambios entre opciones y amplitud de exploración). El objetivo es superar las limitaciones del autorreporte estudiando el comportamiento observado.

### Pregunta de investigación

> ¿Qué perfiles de interacción del cursor aparecen y como permiten entender la búsqueda de información?

### Usuarios beneficiados

- Tomadores de decisión en recursos humanos.
- Profesionales que buscan certificar sus habilidades.
- El equipo investigador de COMPASS, como insumo para mejorar la simulación.

## Datos

Piloto COMPASS (versión CESFAM) aplicado del 3 al 19 de junio de 2026 a estudiantes de pregrado y egresados recientes de carreras de la salud.

- 60 sesiones, una por participante.
- 1.636 decisiones en 28 nodos en los datos fuente; 1.616 decisiones en 27 nodos tras excluir el nodo 24.
- 19.153 eventos del cursor (`hover_enter` / `hover_leave`) en los datos fuente; 18.918 tras la exclusión.

Fuente: respaldo PostgreSQL de COMPASS, exportado a CSV depurado. Las reglas de limpieza están en [data/README.md](data/README.md) y el diccionario de variables en [data/estructura-datos-compass.md](data/estructura-datos-compass.md).

### Tablas principales para este trabajo

| Archivo | Unidad | Uso |
|---|---|---|
| `data/process_logs.csv` | Un evento del cursor | Secuencia temporal de la exploración: tiempos desde el inicio del nodo, primera y última opción vista, número de cambios |
| `data/option_process_stats.csv` | Sesión × nodo × alternativa | Veces y tiempo total de hover por alternativa, y si fue la elegida |
| `data/explicit_decisions.csv` | Sesión × nodo | Alternativa elegida (variable objetivo), orden, día y bloque horario |
| `data/sessions.csv` | Sesión | Inicio y término de cada sesión |

El repositorio incluye además tablas con etiquetas MLQ-5X y puntajes por usuario (`mlq_labels`, `compass_moda`, `universo_alternativas`, `etiquetas_expertas_moda`, `puntajes_compass`, `puntajes_ext`). Sirven como contexto, pero no son el foco de este trabajo.

### Consideraciones de calidad

- **Dependencia.** Todos los eventos provienen de las mismas 60 personas, así que no son independientes. La validación debe separar por usuario.
- **Exposición desigual.** No todos recorrieron todos los nodos: el nodo 24 solo lo vieron 20 sesiones, y los nodos 20, 27 y 28 los vieron 58 o 59. Que un nodo no aparezca no significa un valor cero.
- **Nodo 24 excluido.** El equipo acordó eliminarlo del análisis por su baja cobertura (20 de 60 personas): con validación por persona sus estadísticas por nodo serían inestables. Se retiran 20 decisiones y 235 eventos, y los archivos fuente no se modifican. Los notebooks 01 a 04 se ejecutaron antes de este acuerdo y todavía incluyen ese nodo; deben volver a ejecutarse con el filtro aplicado (ver [docs/metodologia-proceso-compass.md](docs/metodologia-proceso-compass.md), sección 3).
- **Atípicos.** Las duraciones por nodo van de 0,42 s a 211,38 s. Se conservan y se reportan junto con la mediana y el promedio.
- **Muestra.** El respaldo trae 5 sesiones adicionales que se excluyen; se trabaja con los IDs de las 60 depuradas.

## Metodología

El ETL se hace en Python. Primero se extraen y validan las tablas. Luego se resumen los eventos antes de unirlos, para no duplicar decisiones ni tiempos. Por último se unen proceso y decisiones por `session_id + node_id`, agregando `option_id` cuando el análisis es por alternativa.

El resultado son dos tablas de análisis, una para cada línea de trabajo:

| Línea | Tabla | Método | Evaluación |
|---|---|---|---|
| Perfiles del cursor | Por usuario | Clustering jerárquico (Ward) sobre indicadores estandarizados y ajustados por nodo: tiempo típico, cambios entre opciones y amplitud de exploración. Se comparan entre 2 y 4 grupos. | Silhouette, tamaño de los grupos y estabilidad ante remuestreo y distintos conjuntos de nodos |
| Predicción de la alternativa | Por decisión | Regresión logística multinomial y árbol de clasificación, usando el nodo y los eventos previos al clic | Matriz de confusión, F1 macro y exactitud, comparadas con la alternativa más frecuente (global y por nodo) |

## Análisis

| Notebook | Pregunta |
|---|---|
| `data/process_logs.csv` | Entradas y salidas del cursor sobre las alternativas. |
| `data/option_process_stats.csv` | Conteos y tiempo sobre cada alternativa por visita. |
| `data/explicit_decisions.csv` | Alternativa elegida y orden de decisión, con una fila por visita conservada. |
| `data/sessions.csv` | Participante e inicio y término de cada sesión del piloto. |
| `data/eventos_decision.csv` | Marcas de tiempo de las decisiones, incluidas repeticiones. |
| `data/consultas_recursos.csv` | Aperturas y cierres de correos y documentos. |

Las reglas de limpieza y la procedencia de los CSV están en el [README de datos](data/README.md). El [diccionario](data/estructura-datos-compass.md) describe las tablas de COMPASS.

## Notebooks

| Notebook | Qué hace |
|---|---|
| [01 · Preprocesamiento para el LSTM](notebooks/01_preprocesamiento_lstm.ipynb) | Ordena y valida los eventos de cada visita, prepara la entrada del LSTM con siete valores por evento y una máscara para el relleno, vincula las consultas con la decisión siguiente y muestra los descriptivos del piloto. |
| [02 · Microestrategias y trayectorias](notebooks/02_microestrategias_tsml.ipynb) | Reutiliza el preprocesamiento. Un autoencoder LSTM resume cada visita, PCA reduce la representación y un GMM agrupa las visitas. Un modelo de estados latentes estudia las transiciones en el orden real de los nodos. Incluye el cruce con consultas a correos y documentos. |

## Ejecutar el análisis

Se probó con **Python 3.12**. Para preparar un entorno que ejecute ambos notebooks, instala las dependencias y registra el kernel:

```bash
python -m pip install ipykernel numpy pandas matplotlib scikit-learn torch hmmlearn
python -m ipykernel install --user --name compass-tsml --display-name "Python (COMPASS TSML)"
```

Abre el repositorio en VS Code o Jupyter y selecciona **Python (COMPASS TSML)**. Puedes ejecutar el 01 para revisar la preparación y los gráficos. El 02 lee del 01 las celdas de preprocesamiento que necesita y las ejecuta en su propio kernel.

## Resultados del piloto

- **Reconstrucción.** En personas reservadas, el LSTM reconstruyó la alternativa según su orden de visita en el 84,9 % de los eventos, frente al 53,5 % de la referencia por posición. Los cuatro componentes de PCA usados para agrupar conservaron el 95,1 % de la variación de la representación.
- **Microestrategias.** La solución de cuatro grupos se eligió por interpretación conductual. Los perfiles son Comparación constante, Inspección detenida, Barrido rápido y Revisión de las mismas opciones. Este último fue el más frecuente, con 732 visitas (44,7 %).
- **Trayectorias.** Se observaron 1.037 cambios de microestrategia en 1.576 pasos entre nodos. La solución de dos estados tuvo un desempeño en prueba muy parecido al modelo de un solo estado y se interpreta como exploratoria.
- **Consultas.** En 330 visitas se abrió al menos un correo o documento (20,2 %). La diferencia en frecuencia entre Barrido rápido e Inspección detenida al comparar dentro del mismo nodo fue de +1,4 puntos porcentuales, con un intervalo del 95 % de −4,6 a +7,9.

Queda pendiente evaluar si las microestrategias se relacionan con la calidad de las decisiones o con las dimensiones de liderazgo reflejadas en las alternativas, según lo que mida la nueva pauta de puntajes.

Las tareas del equipo se gestionan en GitHub con las [plantillas de issues](.github/ISSUE_TEMPLATE/).
