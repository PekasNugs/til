# Metricool RSS autolists: why they were posting old news

**Date:** December 17, 2026

## The problem

My three Metricool RSS autolists (science news, recipes, and Norway stories) were posting very old content: stories from 2021–2022 instead of the latest from the feed.

## The diagnosis

Three things combined:

1. **The queue held 201 items**, above the autolists' 200-post limit.
2. **Repeat was on**: every published post went back to the end of the queue and recycled forever.
3. **New RSS posts entered at the end** of the queue, behind hundreds of old items. Their turn never came.

## The fix

In each autolist:

1. Turn **Repeat** off, so published posts leave the queue.
2. Delete the entire old backlog.
3. Re-import the RSS with **"Add new posts at the beginning of the autolist"** enabled, so new items enter at the front.
4. Trim the queue to the **10 most recent items**.

## The lesson

A publishing queue is a system: if input exceeds output (the MIT feed publishes ~12 stories a week, the autolist only 2), the queue grows without control and content ages in line. It needs periodic pruning — in my case, a monthly review to keep it at ~15 recent items.

---

# Autolistas RSS en Metricool: por qué publicaban noticias viejas

**Fecha:** 17 de diciembre de 2026

## El problema

Mis tres autolistas RSS de Metricool (noticias de ciencia, recetas y Noruega) publicaban contenido viejísimo: historias de 2021–2022 en vez de las más recientes del feed.

## El diagnóstico

Tres cosas se combinaban:

1. **La cola tenía 201 elementos**, por encima del límite de 200 de las autolistas.
2. **Repeat estaba activado**: cada post publicado volvía al final de la cola y se reciclaba para siempre.
3. **Los posts nuevos del RSS entraban al final** de la cola, detrás de cientos de elementos viejos. Nunca les tocaba turno.

## La solución

En cada autolista:

1. Apagar **Repeat**, para que lo publicado salga de la cola.
2. Borrar el backlog viejo completo.
3. Reimportar el RSS activando **"Add new posts at the beginning of the autolist"**, para que lo nuevo entre al principio.
4. Recortar la cola a los **10 elementos más recientes**.

## La lección

Una cola de publicación es un sistema: si la entrada es mayor que la salida (el feed de MIT publica ~12 historias por semana y la autolista solo 2), la cola crece sin control y el contenido envejece en la fila. Hay que podarla periódicamente — en mi caso, una revisión mensual para dejarla en ~15 elementos recientes.
