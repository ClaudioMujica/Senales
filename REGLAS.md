# Reglas de Señales

> Antes de cambiar el código, leer este archivo y avisarle a Junior si un cambio rompe una regla.

Reglas tomadas del código de la B4.77 (23/12/2026) y de lo que Junior fue definiendo. Si el código y este archivo no coinciden, hay que avisar antes de tocar nada.

## Palabras
- **Cruzada:** una temporalidad con tendencia marcada (▲ o ▼) y el precio en contra (tendencia alta con precio bajo, o al revés).
- **Largo:** se analiza con 1A, 3M, 1M y semana. 1A es el padre: si no está cruzada, no hay señal.
- **Rápido:** se analiza con 1M, semana, día y hora. 1A y 3M quedan como referencia.

## Clasificación en largo
- 1A sin marcar o neutra: sin clasificar.
- 1A cruzada: LP.
- 1A y 3M cruzadas: P3.
- 1A, 3M y 1M cruzadas: P2.
- 1A, 3M, 1M y semana cruzadas: P1.

## Cadencia en largo (cada cuánto vuelve)
- P1 todos los días, P2 cada 7, P3 cada 15, LP cada 30, sin clasificar cada 90.
- "Revisar en…" (botón de Analizar): una revisión extra, una sola vez; después la fila vuelve a su ciclo. No existe en P1.

## Oro en rápido
- Oro = 1M, semana, día y hora cruzadas en la misma dirección. En rápido solo cuenta el oro.

## Cadencia en rápido
- Oro: todos los días.
- 1M y semana cruzadas: todos los días.
- Solo 1M cruzada: cada 5 días.
- 1M sin cruzar: cada 15 días.
- Las de 1M cruzada no se revisan todos los días: solo el día que les toca. Ese día son prioridad.

## Topes y prioridad
- Cupo único de 40 por día: el largo recibe lo que dejan libre las rápidas y los P1.
- Rápido: tope diario de al menos 15 (carga normal x1,1).
- Oro y las de 1M cruzada (diarias y cada 5) nunca se corren por el tope. Usan cupo, así lo que espera primero es lo de 15 días.
- Sin domingos. El sábado solo Cripto.

## Balanceo (BALANCEAR)
- Solo mueve largo, nunca P1. Reparte lo vencido hacia adelante con el tope del día.
- Hasta 3 sin clasificar vencidas por día pasan antes que las LP.
- Corre solo una vez por día al abrir y al restaurar una copia. Usa un campo aparte (proxBal) y no toca la fecha real de revisión.

## Qué cuenta como revisada
- **Largo:** tocar 1A o 3M en la tabla de largo la da por revisada hoy. Desde el análisis de rápido, el largo queda revisado al tocar 1A y 3M el mismo día.
- **Rápido:** la fila queda hecha cuando tocaste hoy 1M, semana, día y hora, o con el botón ✓ Sin cambios / ✓ Listo. Un solo toque no alcanza (B4.76).
- ✓✓ Las dos da por revisados largo y rápido a la vez.
- Tocar un casillero ya marcado lo confirma; recién un segundo toque en el mismo día lo borra.

## Avisos
- **HOY · MIRÁ SEMANA:** una rápida atrasada 7 días o más pasada su cadencia (por ejemplo, 12 días con 1M cruzada o 22 días con 1M sin cruzar). Se va cuando la fila queda hecha.
- **Cartel de cada fila del Plan de hoy:** una línea con un solo verbo que dice qué hacer. Con 1M cruzada arranca por semana, porque ahí se ve si está la entrada.

## Orden del Plan de hoy
1. Operando.
2. Programadas cuya hora llegó.
3. P1 de largo.
4. Oro.
5. Rápido con 1M cruzada, las más atrasadas primero.
6. El resto de rápido.
7. Largo, por categoría, de la que tiene más pendientes a la que tiene menos.

## Nombres de botones
- ✓ Sin cambios (no tocaste nada) / ✓ Listo (cambiaste algo) / ✓ Hecha.
- Analizar (antes Detalle o INFO): abre el análisis de la señal.
- Plan de hoy (antes Pendientes o Panel de acción): la lista grande de todo lo que hay que hacer.
- ACCIONAR: lleva a la próxima señal. Siguiente ▸ muestra cuál viene.

## Cómo se trabaja la app
- Cada versión aprobada cambia de número (B4.xx). Para ver la nueva en el iPad: abrir con ?v=NN.
- Nunca sacrificar velocidad. Las animaciones son finas, sin distraer, en una app seria.
- Respetar la lógica de Junior y no quitar funciones.
- Nombres de acciones en MAYÚSCULA, tal cual figuran en IQ Option; "&" se escribe "Y" (SYP500).
