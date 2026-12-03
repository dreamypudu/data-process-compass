# Datos limpios — COMPASS

Los archivos del cursor, las decisiones y las sesiones provienen del respaldo `dump-compass-202608030129.sql` del 3 de agosto de 2026. Los eventos de decisión con hora y las consultas a recursos provienen de `dump-compass-202609221149.sql` del 22 de septiembre de 2026.

## Reglas de limpieza aplicadas

1. **Decisiones repetidas.** En 19 pares (usuario, nodo) se registraron dos
   decisiones con alternativa distinta dentro de la misma sesión. En 17 de ellos
   el desfase entre los órdenes de decisión equivale al largo de la secuencia
   (cinco nodos en la secuencia 1, cuatro en la secuencia 4), lo que corresponde a
   una repetición completa de la secuencia tras un fallo de la plataforma durante
   la aplicación. El par restante presenta órdenes consecutivos, compatible con un
   doble registro del mismo evento. En todos los casos se conserva la decisión de
   mayor `decision_order`.

2. **Nodos revisitados en datos de proceso.** Cuando un nodo tiene dos bloques de
   eventos, se conserva el de mayor `process_log_id`.

3. **Sesiones de prueba.** Dos usuarios sin decisiones registradas quedan fuera al
   no aparecer en `explicit_decisions`. `sessions.csv` se filtró en consecuencia y
   se le quitó la columna `payload`, que duplica el contenido ya normalizado.

## Contenido

| Archivo | Filas | Descripción |
|---|---|---|
| `explicit_decisions.csv` | 1 636 | Una fila por decisión: usuario, nodo, alternativa elegida y efectos |
| `mlq_labels.csv` | 1 636 | Misma unidad, con las nueve medianas expertas de la alternativa elegida |
| `process_logs.csv` | 19 153 | Eventos `hover_enter` / `hover_leave` con marca de tiempo y agregados por nodo |
| `option_process_stats.csv` | 4 416 | Permanencia y número de consideraciones por alternativa |
| `sessions.csv` | 60 | Una fila por sesión |
| `eventos_decision.csv` | 1 681 | Eventos de decisión con hora, incluidas las repeticiones que delimitan las ventanas de consulta |
| `consultas_recursos.csv` | 982 | Aperturas de correo y documentos con hora de apertura, cierre y duración |

## Cifras de referencia

- 60 participantes
- 28 nodos de decisión; 24 fueron recorridos por los 60
- Nodos por participante: mínimo 25, máximo 28, media 27,3
- Una fila por sesión y nodo en `explicit_decisions.csv`. Los registros de eventos pueden tener varias filas por visita.
- `mlq_labels` y `explicit_decisions` cubren exactamente el mismo conjunto de pares

## Consultas a recursos

El export de recursos se restringe a las 60 sesiones de `sessions.csv`, iniciadas hasta el 19 de junio de 2026 inclusive, en hora de Santiago. La hora de apertura viene de `mechanic_events` y la duración se recupera de `canonical_actions`, `email_action_details` y `document_action_details`. Quedaron fuera cuatro registros de correo abiertos y cerrados antes de su sesión.

El [notebook de preprocesamiento](../notebooks/01_preprocesamiento_lstm.ipynb) reconstruye las ventanas entre decisiones a partir de los CSV. De las 982 aperturas registradas, 973 corresponden a visitas conservadas, seis ocurrieron después de la última decisión de su sesión y tres se asociaron a visitas repetidas descartadas.
