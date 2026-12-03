# COMPASS · Microestrategias de decisión

Trabajo semestral de Machine Learning y Business Intelligence, Departamento de Ingeniería Industrial, Universidad de Concepción (2026).

**Integrantes** · Gustavo Ignacio Lara Urrutia y Catalina Andrea Alcayaga Pavez

**Profesores** · PhD Juan Carlos Caro Seguel y PhD Sebastián Rodríguez

COMPASS es una simulación gamificada de decisiones de gestión en salud. El participante asume la dirección de un CESFAM y elige entre tres alternativas en cada nodo. El juego registra el movimiento del cursor y las consultas de correo y documentos antes de decidir.

**Pregunta de investigación.** ¿Qué formas de explorar las alternativas aparecen en cada visita, cómo cambian a lo largo del recorrido y qué relación tienen con la consulta de información?

El análisis aporta evidencia descriptiva para equipos de investigación y formación que trabajan con simulaciones de gestión en salud.

## Datos del piloto

El piloto de la versión CESFAM se realizó del 3 al 19 de junio de 2026 con estudiantes y egresados recientes del área de la salud. El análisis usa **60 participantes, 1.636 visitas a 28 nodos y 19.153 eventos del cursor**. Se conserva N24, visitado por 20 personas. Cada participante aporta entre 25 y 28 visitas.

| Archivo | Qué registra |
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
- **Microestrategias.** La solución de cuatro grupos se eligió por interpretación conductual. El BIC siguió bajando hasta siete, el mayor número evaluado. Los perfiles son Comparación constante, Inspección detenida, Barrido rápido y Revisión de las mismas opciones. Este último fue el más frecuente, con 732 visitas (44,7 %).
- **Trayectorias.** Se observaron 1.037 cambios de microestrategia en 1.576 pasos entre nodos. La solución de dos estados tuvo un desempeño en prueba muy parecido al modelo de un solo estado y se interpreta como exploratoria.
- **Consultas.** En 330 visitas se abrió al menos un correo o documento (20,2 %). La diferencia en frecuencia entre Barrido rápido e Inspección detenida al comparar dentro del mismo nodo fue de +1,4 puntos porcentuales, con un intervalo del 95 % de −4,6 a +7,9.

Queda pendiente evaluar si las microestrategias se relacionan con la calidad de las decisiones o con las dimensiones de liderazgo reflejadas en las alternativas, según lo que mida la nueva pauta de puntajes.

Las tareas del equipo se gestionan en GitHub con las [plantillas de issues](.github/ISSUE_TEMPLATE/).
