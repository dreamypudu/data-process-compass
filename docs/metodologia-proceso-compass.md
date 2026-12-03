# Metodología para analizar los datos de proceso de COMPASS

> Propuesta histórica de una etapa previa. El [README del proyecto](../README.md) resume la implementación vigente, que analiza 28 nodos en el orden real de visita.

**Fecha:** 1 de diciembre de 2026.  
**Estado:** propuesta metodológica; no describe una nueva ejecución ni resultados obtenidos.  
**Referencia:** adaptación del enfoque de dos capas de Joaquín Andrés Aravena Uribe, *Caracterización y dinámica de las estrategias de resolución en evaluaciones de programación mediante aprendizaje profundo secuencial y modelos de transición latente* (2026).

## 1. Propósito y alcance

El objetivo es caracterizar la interacción de cada participante en cada decisión de COMPASS y estudiar cómo cambia esa interacción durante la simulación. La pregunta principal es:

> ¿Qué patrones de interacción aparecen por episodio de decisión y cómo se mantienen o cambian dentro de la trayectoria de un participante?

Las preguntas complementarias son si las trayectorias se asocian con las alternativas elegidas, las etiquetas expertas, el MLQ externo, el contexto de aplicación y, cuando existan registros suficientes, el tiempo disponible y el cumplimiento de compromisos.

El análisis será exploratorio para el piloto actual. No se interpretarán los patrones del cursor como tipos de liderazgo, diagnósticos psicológicos, medidas directas de atención o evidencia causal de fatiga. Una permanencia del cursor no demuestra lectura; elegir rápido tampoco demuestra impulsividad.

La unidad inicial será **sesión × episodio de decisión**, conservando el orden de eventos. Solo después se construirán representaciones por fase y participante. Esto evita que un promedio global oculte, por ejemplo, mucha exploración inicial seguida de poca exploración al final.

## 2. Qué se conserva del estudio de Joaquín y qué se adapta

| Elemento | Estudio de referencia | Adaptación a COMPASS |
|---|---|---|
| Participantes | 288 estudiantes | 60 participantes en el piloto disponible |
| Tarea | Programación con respuestas correctas | Decisiones de gestión en salud; no se presume una respuesta única correcta |
| Tiempo | 20 minutos para la evaluación | Restricciones por bloque mencionadas en el feedback; verificar su implementación y registro |
| Primera unidad | Estudiante × pregunta | Sesión × episodio de decisión |
| Representación | Autoencoder LSTM bidireccional; vector de 128 dimensiones | Autoencoder secuencial compacto, comparado con indicadores observables; tamaño por validar |
| Reducción | PCA a 30 componentes, 92,5 % de varianza | PCA ajustado en entrenamiento; no copiar dimensiones ni porcentaje como resultado esperado |
| Primera capa | GMM; cinco microestrategias elegidas por interpretabilidad | GMM y referencia simple; permitir que no haya grupos defendibles |
| Segunda capa | LTA sobre tres fases de cinco preguntas; tres estados | LTA sobre fases auditadas y comparables; número de estados por validar |
| Contraste externo | Acierto, autoeficacia e intervención aleatorizada | Decisiones, etiquetas expertas, MLQ y condiciones observadas; no existe esa intervención en los CSV actuales |

La segunda capa de Joaquín no fue simplemente otro clustering de personas según su volatilidad: fue un **modelo conjunto de medición y transición**. En su primera capa, el BIC no mostró un mínimo claro y cinco componentes se eligieron por interpretabilidad. En la segunda, comparó ocho especificaciones y eligió tres estados con invarianza mediante BIC. Esas decisiones no son parámetros obligatorios para COMPASS.

## 3. Datos disponibles y restricciones verificadas

| Fuente | Filas actuales | Función |
|---|---:|---|
| `data/explicit_decisions.csv` | 1.636 | Decisión final, orden, nodo, secuencia, día y bloque |
| `data/process_logs.csv` | 19.153 | Eventos y agregados repetidos; incluye la lista `events` del episodio |
| `data/option_process_stats.csv` | 4.416 | Agregados de interacción por alternativa observada |
| `data/sessions.csv` | 60 | Sesiones, participantes, versión e inicio y término |
| `data/puntajes_ext.csv` | 60 | Puntajes externos: confirmar instrumento, escala, aplicación y correspondencia de IDs |
| `data/puntajes_compass.csv` | 60 | Puntajes derivados de elecciones; no son un criterio externo independiente |
| `data/mlq_labels.csv`, `data/compass_moda.csv` | 1.636 cada una | Etiquetas de alternativas elegidas; comprobar diferencia entre mediana y moda |
| `data/etiquetas_expertas_moda.csv`, `data/universo_alternativas.csv` | 84 cada una | Catálogo y etiquetas; auditar disponibilidad real de alternativas |

**Exclusión del nodo 24.** El equipo acordó eliminar del análisis el nodo 24 (`MLQ5X_D4S19_N24_GUZMAN_BOX1_BROKEN_PROMISE`), porque solo lo vieron 20 de las 60 personas y no alcanza para estimar de forma estable sus estadísticas por nodo. Tras la exclusión quedan 27 nodos, 1.616 decisiones (se retiran 20), 18.918 eventos (se retiran 235) y 4.361 filas en `option_process_stats` (se retiran 55). Las cifras de la tabla anterior corresponden a los archivos fuente, que permanecen intactos; el filtro se aplica al construir `episodios_auditados` y se reporta junto con las demás exclusiones. Esta exclusión ya se aplica en `puntajes_compass`.

El diccionario también describe acciones esperadas, acciones canónicas, comparaciones y eventos de mecánicas, pero esos archivos no están en el conjunto actual. Su análisis será una extensión condicionada a disponer de los datos; no se supondrá que ya existen.

Los CSV no permiten reconstruir una trayectoria espacial continua del cursor solo por registrar hover. No se calcularán velocidad, aceleración, distancia o curvatura si no existen coordenadas y marcas temporales adecuadas.

### 3.1. Advertencias conocidas

- En revisiones anteriores se observaron tres pares sesión–nodo con dos alternativas marcadas mediante `is_selected`. Se debe volver a comprobar y conciliar con la decisión final.
- La lista completa `events` y los agregados del nodo se repiten por evento. No se concatenará esa lista por cada fila, porque multiplicaría artificialmente la secuencia.
- El primer hover aparece con una mediana cercana a 35 ms desde el inicio. Puede ser consecuencia de la posición heredada del cursor y del renderizado.
- `sin_hover_en_t`, en el notebook 03, representa ausencia de hover activo en el instante `t`, no ausencia de cualquier hover previo. Se necesitan dos indicadores distintos.
- Hay cuatro textos ausentes en `universo_alternativas.csv`. No se concluirá que esas opciones no existían; algunas aparecen en registros de hover. Se contrastará con el catálogo original.
- Los 19.153 eventos y las 1.636 decisiones pertenecen a 60 personas: no constituyen observaciones independientes de 19.153 o 1.636 participantes.

## 4. Organización del análisis y trazabilidad

Antes de ajustar modelos, guardar un manifiesto con los nombres y hashes de archivos, fecha de extracción, versión de COMPASS, reglas de limpieza, versiones de paquetes y semillas. Los archivos fuente permanecerán intactos.

Definir y congelar una configuración de análisis con métricas primarias, candidatos de modelos, criterios de selección y análisis de sensibilidad. Registrar cualquier cambio posterior como exploratorio.

Se propone continuar en Python para aprovechar los notebooks existentes. Una extracción previa en R es compatible si deja productos y reglas reproducibles. La elección del lenguaje no cambia la metodología.

Entregables de esta etapa: manifiesto, configuración y diccionario que distinga campos observados, derivados e inferidos.

## 5. Etapa 1: auditar identidad, episodios y coherencia

### 5.1. Identificar el episodio correcto

Para el piloto depurado puede usarse `session_id + node_id` si se verifica que hay una sola visita conservada. Para nuevas versiones, crear `episode_id` o `visit_id`: un nodo revisitado puede producir un episodio distinto.

No confundir el identificador de un bloque de proceso con el identificador de una fila-evento. Documentar qué representa `process_log_id` antes de usar su máximo para elegir una visita.

La política de repetición debe ser explícita. El estudio de Joaquín conservó el primer intento válido; la limpieza documentada en COMPASS conserva determinadas decisiones posteriores tras fallos. No cambiar esa política silenciosamente para imitar el estudio de referencia. Evaluar sensibilidad con los intentos originales solo si se recupera el respaldo.

### 5.2. Comprobaciones obligatorias

1. Verificar correspondencia de participantes entre sesiones, decisiones, puntajes y proceso.
2. Comprobar unicidad de la clave de cada tabla y cardinalidad de cada unión.
3. Comparar `option_id` elegido con `final_choice` y con `is_selected`.
4. Verificar si `is_decision` permite separar decisiones sustantivas de avances narrativos.
5. Revisar orden de decisión, secuencia narrativa y visitas repetidas.
6. Comparar los agregados repetidos dentro de cada episodio: si difieren, no conservar arbitrariamente la primera fila.
7. Separar nodos no recorridos, episodios sin telemetría y decisiones omitidas. No codificarlos como tiempo cero o patrón mínimo.
8. Reportar decisiones excluidas y participantes afectados, con motivo. La exclusión acordada del nodo 24 (20 decisiones, 20 participantes, 235 eventos) se registra con el motivo «cobertura insuficiente: 20 de 60 personas».

Producto: `episodios_auditados`, con una fila por episodio, decisión final, cobertura y banderas de calidad.

## 6. Etapa 2: reconstruir las secuencias temporales

### 6.1. Elegir y verificar la fuente de eventos

Comparar una muestra y después la totalidad de las listas `events` con las filas-evento. Si coinciden, usar una sola representación canónica. Si no, documentar qué fuente conserva el registro más completo y por qué.

Conservar para cada evento `session_id`, `user_id`, `episode_id`, `node_id`, posición original, tipo, alternativa y tiempo original. Convertir el tiempo a relativo al inicio del episodio únicamente tras confirmar que ambas marcas usan el mismo reloj y unidad:

`t_rel_ms = timestamp_evento - start_time_episodio`.

Las marcas pueden ser relativas al reloj del navegador y no fechas calendario. No unirlas directamente con el inicio de sesión como si fueran UTC.

### 6.2. Reconstruir intervalos de hover

Recorrer los eventos en orden y mantener la alternativa activa:

1. Una entrada desde un estado no activo abre un intervalo.
2. Una salida correspondiente lo cierra.
3. Una entrada duplicada sobre la misma alternativa no cuenta automáticamente como una nueva visita; marcarla y aplicar una regla reproducible.
4. Una entrada en otra alternativa cierra la anterior en ese instante si faltó su salida; registrar la reparación.
5. Una salida sin entrada se marca como inconsistente; no inventar una duración previa.
6. Si queda un intervalo abierto, cerrarlo en el término del episodio solo cuando esa marca sea válida. En predicción, cerrarlo en el corte disponible.

En empates temporales, conservar el orden original si existe. Detectar tiempos negativos, eventos posteriores al término, sumas de permanencia superiores a la duración y valores no finitos. No corregirlos sin dejar una bandera.

No atribuir automáticamente al clic cada último hover. Para caracterización retrospectiva, conservarlo e incluir una sensibilidad que quite el tramo terminal. Para predicción temprana, excluir todo evento posterior al corte.

### 6.3. Distinguir observación de interpretación

Registrar por separado:

- `sin_hover_previo_en_t`: no hubo entrada antes de `t`.
- `sin_hover_activo_en_t`: no hay intervalo activo en `t`.
- `primer_hover_inmediato`: entrada muy cercana al renderizado; umbral técnico sujeto a sensibilidad.
- `tiempo_sin_hover`: tiempo fuera de alternativas; no equivale a inactividad o lectura del enunciado.

Producto: eventos canónicos e intervalos de hover, con trazabilidad de reparaciones y discrepancias.

## 7. Etapa 3: definir las fases antes de estudiar transiciones

No trasladar las etiquetas fácil, media y difícil a COMPASS sin evidencia independiente de dificultad. Las fases deben representar ocasiones comparables y tener una interpretación temporal defendible.

### 7.1. Discrepancia que debe resolverse

En los CSV actuales, `day` toma valores 3, 4, 5, 6, 7 y 10. Los nodos contienen identificadores como `D1`, `D2` o `D3`, que no coinciden necesariamente con ese campo. Además, `day` y `time_slot` podrían reflejar el momento efectivo de ejecución y no el capítulo previsto.

Auditar esa diferencia con el esquema y el código de la simulación. Crear una tabla `fases_nodos` que separe **fase narrativa prevista**, **día/bloque de ejecución** y **posición efectiva del episodio**. No extraer la fase de una expresión regular y asumir que es correcta.

### 7.2. Jerarquía de decisiones

1. Preferir fases narrativas o bloques confirmados por el equipo, compartidos y suficientemente observados.
2. Elegir un núcleo de nodos comparables y documentar las ramas opcionales. El nodo 24 queda fuera por acuerdo del equipo (sección 3); los 27 nodos restantes son el punto de partida.
3. Evaluar inicio, medio y final del recorrido observado como sensibilidad descriptiva. Esta división cambia la composición entre personas y no equivale a fases comunes.
4. Si no existe comparabilidad suficiente, analizar trayectorias continuas por episodio y posponer el LTA.

Para adaptar el tensor de Joaquín, usar posiciones de ítems comparables por fase. Si cambia el conjunto de nodos, explicar cómo se construyen los indicadores y si la igualdad entre fases es defendible. No rellenar huecos con nodos distintos sin indicarlo.

### 7.3. Ausencias y ramificación

Separar ausencia por rama no habilitada, omisión, fallo de registro y cierre anticipado. Un valor ausente puede omitirse del aporte observado a la verosimilitud bajo los supuestos del modelo, pero eso no elimina el sesgo si la ausencia depende de conducta o estado. Hacer sensibilidad en el núcleo común y reportar cobertura por fase.

Producto: tabla de asignación a fases, razones de ausencia y decisión documentada sobre si procede el LTA.

## 8. Etapa 4: construir dos representaciones complementarias

### 8.1. Indicadores observables de referencia

Calcular por episodio duración, tiempo por alternativa, número de entradas robustas, cambios de hover, revisitas, cantidad y proporción de alternativas exploradas, fracción de tiempo sin hover y distribución relativa de permanencias. Si se calcula entropía de permanencias, explicarla como dispersión del tiempo entre opciones, no como incertidumbre psicológica.

No llamar cambios de respuesta a los cambios del cursor: el piloto puede no permitir revisar una selección como en PoCoPI. Identificar qué acciones están realmente registradas.

Para la capa conductual principal, excluir MLQ, puntajes expertos, consecuencias, alternativa final y variables definidas mediante la opción elegida. Conservar esas variables para contrastes posteriores. Esto reduce la circularidad entre patrón y elección.

Transformar tiempos con `log1p` cuando corresponda. Estimar escalas y, si se utiliza, el ajuste por nodo **solo en entrenamiento**. Comparar resultados sin ajuste y con ajuste por nodo: el segundo puede retirar tanto diferencias de contenido como señal relevante.

El nodo 24 no participa del ajuste ni del agrupamiento (sección 3). Con cinco particiones por persona habría quedado con unas 16 observaciones de entrenamiento, insuficientes para estimar su media y su desviación. Los 27 nodos restantes tienen entre 58 y 60 personas, por lo que no requieren un tratamiento especial.

### 8.2. Secuencias para el autoencoder

La entrada será la secuencia completa de cada episodio: tipo de evento, intervalo temporal y relación entre alternativas. La representación concreta se fijará tras auditar los datos.

No asumir que A significa el mismo contenido en todos los nodos. Comparar una codificación por posición A/B/C con otra por orden de primera visita —primera alternativa visitada, segunda y tercera—, conservando la correspondencia original para reconstrucción. La segunda preserva revisitas sin identificar una competencia por letra. Ninguna resuelve por sí sola el efecto de posición o del contenido.

Usar categorías codificadas como tales, no A=0, B=1 y C=2 como si la distancia tuviera significado. Representar los intervalos con una transformación y escala ajustadas en entrenamiento. Las secuencias de longitud variable requieren padding y una máscara; el relleno no participa en la pérdida ni representa eventos reales.

Si se fija un máximo de longitud, elegirlo en entrenamiento y reportar truncamientos. Comparar una representación por intervalos con otra por eventos si el costo es razonable. El tiempo total y el orden original deben seguir disponibles para interpretar los resultados.

## 9. Etapa 5: separar participantes y ajustar la representación

### 9.1. Separación por persona

Usar validación externa de cinco particiones por `user_id`, con todas las sesiones de una persona en el mismo grupo. Con 60 personas esto deja aproximadamente 48 para entrenamiento y 12 para evaluación por partición. Las decisiones no se repartirán aleatoriamente entre ambos conjuntos.

Dentro del entrenamiento se seleccionan transformaciones, arquitectura y parámetros mediante una separación adicional por persona. El conjunto de evaluación externo no se usa para elegir dimensiones, número de grupos ni nombres favorables a los contrastes externos.

El pipeline evaluado debe incluir reconstrucción parametrizada, escalado, ajuste por nodo, autoencoder, PCA, GMM y, si procede, LTA. Los pasos deterministas de integridad pueden ejecutarse antes, dejando intactos los datos de evaluación.

### 9.2. Autoencoder LSTM bidireccional

Implementar un codificador que comprima la secuencia y un decodificador que la reconstruya. Para el piloto, comparar pocas arquitecturas compactas; por ejemplo, representaciones latentes de 8 o 16 dimensiones y una alternativa mayor solo si aporta una mejora reproducible. Estos valores son candidatos, no hallazgos ni mínimos requeridos.

La pérdida combinará reconstrucción de categorías y de tiempos, con pesos explícitos. Evaluar ambas partes por separado para evitar que reconstruir muchas categorías frecuentes o tiempos domine la selección. Aplicar parada temprana usando personas de validación interna y repetir con varias semillas.

Comparar contra un predictor de frecuencias/tiempos típicos y contra los indicadores observables. Reportar error por participante, nodo y longitud, y revisar ejemplos reconstruidos. Una pérdida baja no prueba validez psicológica ni existencia de grupos.

El modelo bidireccional utiliza el episodio completo y sirve para caracterización retrospectiva. Para uso en tiempo real se necesita otro protocolo, entrenado y evaluado con prefijos disponibles hasta un instante; no reutilizar directamente la reconstrucción completa.

### 9.3. PCA

Ajustar PCA sobre los vectores de entrenamiento, transformar después validación y prueba y reportar la varianza retenida. Comparar sin PCA y con una reducción pequeña. No fijar 30 componentes cuando el vector latente tiene menos dimensiones ni interpretar varianza como porcentaje de conducta comprendida.

Producto: representaciones por episodio y métricas fuera de muestra. El autoencoder solo continúa como representación preferida si aporta información útil y estabilidad frente a la referencia simple; de otro modo se conserva como sensibilidad.

## 10. Etapa 6: primera capa de microestrategias

### 10.1. Agrupamiento conjunto de episodios

Ajustar un GMM a los episodios de entrenamiento, no un GMM independiente por nodo. Así las etiquetas mantienen una definición común y permiten formar trayectorias. Comenzar con K=1 como referencia y comparar un conjunto reducido de candidatos, por ejemplo K=2 a 4.

Preferir covarianzas diagonales o compartidas si las completas son inestables. Documentar regularización, convergencia, semillas y componentes casi vacíos. La dependencia entre episodios de una persona limita la interpretación convencional del BIC: usarlo como criterio auxiliar, junto con evaluación y remuestreo por persona.

### 10.2. Elegir sin forzar grupos

Combinar BIC, densidad predictiva en personas no usadas, estabilidad entre semillas y remuestreos, tamaño efectivo por participantes distintos e interpretación de indicadores originales. El silhouette es auxiliar y puede favorecer particiones de distribuciones asimétricas.

Comparar con datos simulados sin clases discretas que conserven asimetría y dependencia relevante entre indicadores. Una partición estable puede resumir un continuo; no demuestra por sí sola tipos naturales. Si no hay separación defendible, continuar con índices continuos y trayectorias de esos índices.

### 10.3. Describir y guardar incertidumbre

Guardar probabilidades de pertenencia, etiqueta más probable, máxima probabilidad y medida de incertidumbre por episodio. No convertir asignaciones dudosas en certezas.

Nombrar los patrones por observación: «pocas entradas y tiempo corto», «revisitas frecuentes» o «permanencia distribuida». Nombres como impulsivo, eficiente o comprometido requieren evidencia adicional y no se heredarán de Joaquín.

Comparar composición por nodo y fecha, y una sensibilidad sin el hover inicial y sin el tramo terminal. Un grupo que identifica un nodo específico, una reparación técnica o un período de aplicación no debe presentarse automáticamente como estrategia transversal.

Producto: `microestrategias_episodio`, con claves, probabilidades, métricas observadas y banderas.

## 11. Etapa 7: trayectorias antes de la segunda capa

Ordenar los episodios por el orden real auditado y representar las microestrategias a lo largo del recorrido, conservando huecos y límites de fase. Mostrar ejemplos individuales y mapas de secuencias.

Calcular de forma descriptiva proporciones de patrones, cambios entre episodios observados, longitud de rachas y contraste entre fases. Una tasa de cambio usa como denominador los pares válidos; no se consideran contiguos dos episodios separados por una fase desconocida sin indicarlo.

En la alternativa continua, mostrar duración y exploración ajustadas por nodo a lo largo del orden, con diferencias entre fases y pendientes por persona. El signo de una pendiente no identifica su causa.

Este paso sirve para verificar si la agregación por fase conserva cambios relevantes. No usar un segundo clustering de volatilidad como si fuera una réplica del LTA.

## 12. Etapa 8: segunda capa mediante LTA

### 12.1. Condiciones para ajustarlo

Proceder solo si las fases son comparables, hay cobertura suficiente y las microestrategias son interpretables. El LTA estima estados por fase a partir de indicadores categóricos observados y sus transiciones. Con 60 personas, un modelo con muchos indicadores y parámetros puede no ser identificable o producir soluciones de frontera.

Registrar el número de parámetros libres de cada especificación y revisar información efectiva, convergencia, reinicios y sensibilidad. No existe una razón universal observaciones/parámetros que garantice validez.

### 12.2. Estructura y estimación

Construir un tensor participante/sesión × fase × posición comparable. Cada celda contiene la microestrategia observada de ese episodio o una ausencia con causa registrada.

Ajustar conjuntamente:

- `P(S1=s)`: prevalencia inicial del estado de trabajo.
- `P(C=c | S=s, indicador, fase)`: probabilidad de observar una microestrategia dado el estado.
- `P(S(t+1)=b | S(t)=a)`: transición entre fases consecutivas.

La especificación debe declarar si las emisiones dependen de cada posición o comparten parámetros. Comparar alternativas solo cuando representan supuestos defendibles sobre los ítems. La invarianza restringe las emisiones correspondientes entre fases; no convierte automáticamente ítems distintos en equivalentes.

El modelo supone dependencia temporal de primer orden y, en su forma básica, independencia local de indicadores condicionada al estado. Revisar si secuencias narrativas y dependencia entre decisiones hacen esos supuestos poco plausibles.

### 12.3. Selección prudente

Comenzar por un estado como referencia y dos estados como primera alternativa. Evaluar tres únicamente si la cobertura y los ajustes permiten sostenerlo. Comparar con y sin restricciones de invarianza justificadas; preferir una interpretación temporal común si la evidencia lo permite, no imponerla por conveniencia.

Usar BIC como apoyo, estabilidad por remuestreo de personas, verosimilitud en personas reservadas y diagnóstico de asignaciones. Para prueba, mantener parámetros fijos y evaluar la trayectoria completa; para anticipar la próxima fase, condicionar solo en las fases ya observadas.

No concluir que una transición estimada en cero es imposible o que una estimada en uno es una regla permanente. Reportar participantes que respaldan cada transición y sensibilidad a la especificación.

### 12.4. Incertidumbre de las dos capas

La asignación dura del GMM puede propagar errores al LTA. Como referencia transparente, ajustar con etiquetas más probables y repetir usando sorteos de etiquetas desde las probabilidades del GMM; reportar cuánto cambian los resultados. Este procedimiento es una sensibilidad, no una corrección completa del error de medición.

Para intervalos principales, remuestrear participantes y repetir el pipeline completo cuando sea viable, alineando etiquetas entre réplicas por sus perfiles. Separar intervalos condicionales a una segmentación fija de intervalos que incorporan su reestimación. Los intervalos de Wilson sobre conteos de etiquetas fijas pueden describirse, pero no representan toda la incertidumbre del modelo latente.

Si el LTA es inestable, entregar trayectorias continuas y tablas descriptivas de transición entre microestrategias con remuestreo por persona. Es una salida válida y debe presentarse como alternativa, no como LTA ejecutado.

## 13. Etapa 9: relación con decisiones, MLQ y contexto

### 13.1. Preguntas primarias

Fijar un número reducido antes del ajuste: por ejemplo, cambio de exploración entre inicio y final y relación de ese cambio con una dimensión externa previamente elegida. Las demás dimensiones y especificaciones son secundarias/exploratorias. Como ya existen análisis en la misma muestra, las nuevas pruebas no son confirmación independiente.

### 13.2. Estrategia estadística

- Para resultados por persona, usar correlaciones o comparaciones con intervalos y tamaños de efecto, remuestreando personas.
- Para resultados por episodio, reconocer la repetición por participante y el contexto por nodo, mediante modelos mixtos o errores agrupados apropiados; mantener complejidad compatible con 60 personas.
- Para asociaciones con MLQ, permutar resultados externos entre participantes, conservando sus trayectorias completas. Si hay restricciones por aplicación, definir estratos con tamaño suficiente; no permutar eventos individuales como si fueran independientes.
- Aplicar FDR a familias de contrastes declaradas. Si se selecciona la mejor representación o dimensión tras mirar los datos, reconocer esa selección o repetirla dentro de la evaluación correspondiente.
- Evaluar por separado el compuesto transaccional: en el notebook 01 su consistencia sobre subescalas fue baja. Confirmar el instrumento y la forma de agregación antes de usarlo como criterio.

Las etiquetas expertas de elecciones no validan de manera independiente el liderazgo: son derivaciones de esas elecciones. Si se usan variables relativas a la alternativa elegida para formar grupos, su comparación posterior con dicha elección es parcialmente circular y debe señalarse.

### 13.3. Tiempo y condiciones de aplicación

Examinar fecha, versión, dispositivo e instrucciones cuando existan. El piloto muestra diferencias por fecha que deben contrastarse con quien lo aplicó. `version_id=CESFAM` no identifica necesariamente el build exacto.

No afirmar que la presión de tiempo causó cambios basándose solo en el orden. Para comprobar cercanía al vencimiento se necesitan `block_started_at`, `block_deadline_at`, tiempo restante al abrir el nodo, pausas y expiración efectiva. Sin eso, analizar posición y duración como indicadores observados y formular la explicación temporal como hipótesis.

Producto: tablas de asociaciones, intervalos y advertencias de selección, dependencia y contexto.

## 14. Extensión: conducta posterior a la elección

Cuando se incorporen acciones esperadas, canónicas y comparaciones, unir por claves de compromiso y episodio de origen. Medir cumplimiento, oportunidad de actuar, tiempo hasta resolución y motivo de fallo.

Una persona que no tuvo la oportunidad de ejecutar una acción no debe codificarse automáticamente como incumplidora. Distinguir compromiso todavía abierto al cierre, acción incorrecta y ausencia confirmada de acción.

Contrastar si patrones y trayectorias se asocian con conductas posteriores, manteniendo esas conductas fuera de la construcción inicial de microestrategias. Esta extensión no está ejecutable con los diez CSV actuales.

## 15. Uso de los resultados para rediseñar COMPASS

| Hallazgo que podría observarse | Interpretaciones por distinguir | Acción de diseño evaluable |
|---|---|---|
| Menor exploración al final de bloques | Presión temporal, contenido, aprendizaje de interfaz, cansancio | Comparar límites de tiempo en un nuevo piloto |
| Un patrón concentrado en un nodo | Redacción, longitud, posiciones o dificultad específica | Revisar el nodo y probar versiones alternativas |
| Hover inmediato al aparecer opciones | Posición heredada o evento de renderizado | Instrumentar movimiento real y posición inicial |
| Varias alternativas casi nunca elegidas | Distractores poco plausibles, ramas, problemas de registro | Auditar contenido y disponibilidad antes de reescribir |
| Trayectorias asociadas con acciones posteriores | Contexto o diferencias conductuales reales | Validar con nueva muestra y oportunidades equivalentes |
| Continuo sin grupos estables | Variación gradual de interacción | Mostrar métricas y trayectorias sin tipos de usuario |

El informe individual mostrará episodios, cobertura y cambios observados, con incertidumbre. Los percentiles se etiquetarán como relativos al piloto. No traducir una etiqueta de interacción en certificación de habilidades o ranking de liderazgo.

Una validación posterior puede asignar aleatoriamente una modificación concreta —tiempo, redacción u orden visual— con identificadores de alternativa estables. El piloto observacional actual no permite atribuir efectos causales a esos cambios.

## 16. Implementación propuesta y entregables

Estos nombres son una propuesta: no implican que los archivos o modelos ya existan.

| Orden | Notebook propuesto | Salida principal |
|---|---|---|
| 1 | `04_auditoria_secuencias.ipynb` | Informe de calidad, episodios e intervalos canónicos |
| 2 | `05_representacion_microestrategias.ipynb` | Referencia de indicadores, autoencoder/PCA/GMM y evaluación |
| 3 | `06_trayectorias_transiciones.ipynb` | Fases, trayectorias, diagnóstico LTA o alternativa continua |
| 4 | `07_validacion_redisenio.ipynb` | Contrastes externos, sensibilidad e implicaciones de producto |

Conservar los notebooks 01–03 como antecedentes. Antes de reutilizar sus interpretaciones, corregir la confusión entre hover previo y activo y el preprocesamiento global previo a evaluación. La afirmación de que la guía actual no contiene resultados debe contrastarse con los notebooks guardados.

Productos mínimos:

1. Manifiesto de datos, configuración y entorno reproducible.
2. Tablas de episodios, eventos e intervalos, con exclusiones y reparaciones.
3. Mapa auditado de fases y ausencias.
4. Indicadores observables y representaciones aprendidas, si se justifican.
5. Asignaciones y probabilidades por episodio; métricas fuera de muestra.
6. Trayectorias por participante, probabilidades de estado y transiciones cuando sean estimables.
7. Informe de estabilidad, sensibilidad y relación con variables externas.
8. Recomendaciones de diseño trazables a resultados y un plan de validación posterior.

No subir modelos binarios grandes, datos identificables o salidas transitorias sin revisar las convenciones del repositorio. Los gráficos y tablas deben poder regenerarse desde una ejecución limpia.

## 17. Criterios para considerar completo el análisis

- Las claves y cardinalidades están verificadas, y no se duplican eventos por expandir listas repetidas.
- La exclusión del nodo 24 está aplicada de forma consistente en todas las tablas derivadas y documentada con sus conteos.
- Las discrepancias de selección y tiempo tienen una política documentada.
- Las fases representan ocasiones interpretables y las ausencias tienen denominadores explícitos.
- Todas las transformaciones aprendidas usan únicamente entrenamiento en cada evaluación.
- La separación, remuestreo y contrastes respetan al participante como unidad dependiente.
- La representación secuencial se compara con una alternativa observable más sencilla.
- El número de componentes o estados no se fija para reproducir los resultados de Joaquín.
- Se conserva incertidumbre y se acepta una conclusión sin grupos o sin LTA estable.
- Los resultados descriptivos no se presentan como predicción temprana ni como causalidad.
- Cada recomendación distingue evidencia observada, interpretación y experimento futuro.

## 18. Glosario operativo

| Concepto | Significado en esta propuesta |
|---|---|
| Episodio | Una visita concreta a un nodo; puede haber varias en una sesión futura |
| Secuencia | Eventos ordenados dentro de un episodio |
| Microestrategia | Patrón de interacción estimado por episodio, no rasgo psicológico |
| Autoencoder | Modelo que comprime datos y aprende intentando reconstruirlos |
| LSTM bidireccional | Red secuencial que utiliza contexto en ambos sentidos del episodio completo |
| Vector latente | Resumen numérico aprendido; sus dimensiones no tienen nombres psicológicos dados |
| PCA | Reducción lineal de dimensiones basada en la variación de los datos |
| GMM | Mezcla probabilística usada para resumir distribuciones y asignar probabilidades de componente |
| Estado LTA | Modo de trabajo inferido para una fase a partir de varios episodios |
| Invarianza | Restricción para conservar el significado del estado entre ocasiones comparables |
| Transición | Probabilidad de cambiar o permanecer entre estados de fases consecutivas |
| BIC | Criterio de ajuste penalizado por complejidad, sujeto a los supuestos del modelo |
| Estabilidad | Cuánto se mantienen patrones y conclusiones al cambiar muestra, semilla o especificación |
| Fuga de información | Uso, durante el entrenamiento o selección, de información reservada para evaluar |

## 19. Fuentes y límites de la adaptación

- Aravena Uribe, Joaquín Andrés (2026). *Caracterización y dinámica de las estrategias de resolución en evaluaciones de programación mediante aprendizaje profundo secuencial y modelos de transición latente*. Memoria de título, Universidad de Concepción. Archivo proporcionado: `Joaquín Aravena versión final MT.pdf`, en `COMPASS/Papers Lectura/`. Diseño: pp. 23–28; procesamiento y dos capas: pp. 29–30; representación y GMM: pp. 35–38; LTA y transiciones: pp. 41–50; limitaciones: pp. 55–56.
- [README del proyecto](../README.md), [reglas de limpieza](../data/README.md) y [diccionario de datos](../data/estructura-datos-compass.md).
- Los análisis previos de telemetría y MLQ, perfiles del cursor y predicción de alternativas se conservan en el historial de Git.
- Feedback transcrito del profesor revisado en esta conversación: justifica estudiar episodios y trayectorias; no reemplaza una especificación estadística ni constituye una instrucción de fijar cuatro o cinco grupos.

La tesis fundamenta la arquitectura general, pero no proporciona en su texto todos los detalles de codificación de entrada, entrenamiento, selección y validación necesarios para una réplica exacta. Esta propuesta explicita decisiones que deben resolverse para COMPASS y añade controles de validación; no atribuye esos controles a una implementación de Joaquín que no se ha inspeccionado.
