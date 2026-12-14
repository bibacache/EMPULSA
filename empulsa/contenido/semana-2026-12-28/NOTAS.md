# Semana 2026-12-28 (generada en modo autónomo)

Esta corrida se disparó por un trigger programado (fecha del sistema: 14 de diciembre de 2026). Las carpetas `semana-2026-12-14` y `semana-2026-12-21` ya existían completas y con commit, es decir que la semana que comenzaría el lunes siguiente a la fecha del sistema ya estaba generada. Siguiendo la instrucción de nunca regenerar una semana existente, se calculó la semana siguiente a la última carpeta `semana-YYYY-MM-DD` presente (`semana-2026-12-21`): el lunes 28 de diciembre de 2026 al domingo 3 de enero de 2027.

Se siguió la skill vigente (`.claude/skills/contenido-instagram-empulsa.md`) en su modo calendario actual: **5 piezas, de lunes a viernes, sin sábado ni domingo y sin ninguna reel**. El viernes de esta semana cae 1 de enero de 2027; se generó la pieza igual, sin mencionar la fecha ni usar el formato para una pieza de temporada navideña (eso ya se hizo en `carta` del 25 dic).

## Formatos y rotación (regla de los 10 días)

Se revisaron los `manifest.json`/`NOTAS.md` de `semana-2026-12-14` y `semana-2026-12-21` (las 2 semanas anteriores) para calcular el último uso de cada formato:

- timeline: jueves 17 dic
- nota: viernes 18 dic
- whatsapp: jueves 24 dic
- carta: viernes 25 dic
- buscador: miércoles 16 dic
- mito: lunes 21 dic
- boleta: martes 22 dic
- antesdespues: miércoles 23 dic
- tierlist: miércoles 9 dic (semana-2026-12-07)
- editorial: jueves 10 dic (semana-2026-12-07)
- quiz: jueves 3 dic (semana-2026-11-30)
- email: domingo 6 dic (semana-2026-11-30)

Por la regla de no repetir un formato antes de 10 días (disponible = último uso + 10 días), para la semana que empieza el lunes 28 de diciembre: `carta` queda completamente fuera (disponible recién el 4 de enero, un día después del domingo 3 ene con el que cierra la semana). `whatsapp` (disponible el 3 ene) y `antesdespues` (2 ene) solo alcanzarían a calzar el último día o quedan fuera del rango lunes a viernes. `mito` (disponible el 31 dic) y `boleta` (1 ene) sí calzan, justo al final de la semana. El resto ya estaba disponible desde antes: `nota` (disponible el 28 dic, justo ese día), `timeline`, `buscador`, `tierlist`, `editorial`, `quiz` y `email` (con más margen).

Se armó la semana priorizando los formatos con menos margen o más tiempo sin usarse, para no dejarlos sin espacio en semanas futuras:

- Lun 28: `nota` (disponible justo ese día). Fondo claro (amarillo), dinámica reflexionar. Cierra con pregunta, sin botón de WhatsApp en la imagen.
- Mar 29: `quiz` (disponible desde el 13 dic; se priorizó porque llevaba más tiempo sin usarse que `tierlist`, `editorial` o `email`, todos con aún más margen). Fondo oscuro (morado), dinámica jugar. Cierra con pregunta, sin botón de WhatsApp en la imagen.
- Mié 30: `email` (disponible desde el 16 dic; el formato que más tiempo llevaba esperando turno). Fondo claro (crema), dinámica mostrar. Cierra con CTA.
- Jue 31: `mito` (disponible justo ese día). Fondo oscuro (negro), dinámica desmentir. Cierra con CTA.
- Vie 1 ene: `boleta` (disponible justo ese día). Se usaron tonos crema y arena (claros) en las 4 slides para que la semana alternara fondos. Fondo claro, dinámica mostrar. Cierra con CTA.

`timeline`, `buscador`, `tierlist` y `editorial` quedaron disponibles pero no se usaron esta vez (solo había espacio para 5 de los 9 formatos habilitados); quedan con más margen para semanas futuras. No se usó `editorial` (dentro del máximo de 2 permitido).

## Temas de cada pieza

- Lun 28: `nota`, CRM y agente de IA (ángulo nuevo de enero: una lista de propósitos del negocio para el año que empieza, con agente de IA y CRM como los dos primeros en costar si se postergan. Distinto a los checklists anteriores de "antes del lunes", "mitad de semana", "antes del finde" y a los cierres de año del 8 y 18 de diciembre: este mira hacia adelante, no hacia atrás).
- Mar 29: `quiz`, Meta Ads (ángulo nuevo: un negocio que gasta toda la semana en anuncios sin saber qué funcionó, porque nunca definió el objetivo del anuncio antes de subirlo).
- Mié 30: `email`, email marketing (ángulo nuevo: la diferencia entre un correo masivo de liquidación de enero y un correo con contexto que recuerda cuánto tiempo lleva un cliente sin volver. Rubro nuevo, ficticio: peluquería; los rubros anteriores de email marketing habían sido cafetería y los genéricos de "tienda" y "ferretería" que aparecen como contraste en la bandeja, no como protagonistas).
- Jue 31: `mito`, web y SEO (ángulo nuevo: dos creencias no cubiertas antes, tener Instagram no es lo mismo que aparecer en Google para el servicio, y las palabras clave no se escriben una sola vez porque lo que se busca cambia con la temporada. Distinto a los mitos de web y SEO ya usados: Maps y velocidad del 16 nov, mantenimiento y versión móvil del 11 dic).
- Vie 1 ene: `boleta`, CRM (ángulo nuevo y estacional: lo que cuesta no ordenar a los clientes de diciembre cuando vuelven en enero con cambios, devoluciones y preguntas repetidas, mezclados con los contactos nuevos del mes. Distinto a las boletas de CRM anteriores: costo de no tener web del ejemplo de referencia, costo de no ordenar clientes del 22 dic, que no tenía el ángulo de post temporada alta).

## Variedad y reglas cumplidas

- Ningún formato se repite; no se usó `editorial` esta semana (dentro del máximo de 2).
- Fondos alternados sin dos iguales seguidos: claro (nota), oscuro (quiz), claro (email), oscuro (mito), claro (boleta).
- Dinámicas sin repetirse en días consecutivos: reflexionar, jugar, mostrar, desmentir, mostrar (los dos "mostrar" quedan en miércoles y viernes, no son consecutivos).
- Al menos 2 de las 5 piezas hablan directamente de CRM o agente de IA: la nota del lunes (ambos) y la boleta del viernes (CRM).
- Al menos 2 de las 5 piezas cierran sin botón de WhatsApp en la imagen: la nota del lunes y el quiz del martes (ambos cierran con una pregunta para comentarios; el WhatsApp va solo en el caption).
- Servicios representados: CRM y agente de IA (lunes), Meta Ads (martes), email marketing (miércoles), web y SEO (jueves), CRM (viernes).
- No se mencionó Google Ads en ninguna pieza.
- No hay guiones en ningún texto de piezas ni captions (se usó punto, coma, dos puntos y la flecha → para listas).
- Tuteo neutro chileno en todos los textos, sin voseo.

## Pilares

Se usaron los pilares educativo (quiz del martes sobre objetivos de campaña, mito del jueves) y servicios (nota del lunes, email del miércoles, boleta del viernes). No hubo ninguna pieza de "casos de éxito": no existen datos reales de clientes para armar un caso verificable, y esta corrida es autónoma.

## Qué se sustituyó y por qué (excepción de ejecución autónoma)

No existen datos reales de clientes, cifras ni resultados de campañas para construir un pilar de "casos de éxito" verificable, y esta corrida es autónoma (sin nadie presente para aportar un caso real o confirmar un ángulo). Por eso el pilar de casos se sustituyó en las 5 piezas por contenido educativo y de servicios. Las situaciones usan nombres genéricos ("un negocio", "un cliente") salvo en el email del miércoles, donde se usó el nombre ficticio "Matías" y el negocio ficticio "Peluquería Raíces" (igual que "Tienda Centro", "Revista Hogar" y "Ferretería Sur" en los correos de contraste de la bandeja); esa pieza lleva la nota "Ejemplo ilustrativo" en el slide del correo. No se inventó ninguna cifra, testimonio ni resultado real.

## Revisión visual

Se renderizaron las 17 imágenes de las 5 piezas con `render_formato.js` y se revisó cada una: ningún `AVISO` de texto cortado. Solo hubo ajustes automáticos menores de zoom (sin `AVISO`) en los dos slides de checklist de la nota del lunes (0.92) y en el slide de bandeja del email del miércoles (0.92), que no afectaron la legibilidad. No hubo que corregir ni regenerar ninguna pieza.

## Publicación

No se ejecutó `ghl_publish.js` ni ningún script de publicación: las 5 piezas quedan en `empulsa/contenido/semana-2026-12-28/` con sus `spec.json`, `slide-N.jpg` y `caption.txt`, y el `manifest.json` de la semana queda listo en GitHub (rama `main`) para que la Ingesta y el Publicador de Make lo tomen en su próxima ejecución.
