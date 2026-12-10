# Cómo se actualiza el panel

## Las 4 páginas
| Página | Formato | Para | Hitos |
|---|---|---|---|
| `index.html` | vertical 9:16 | Madrid | sí |
| `horizontal.html` | horizontal 16:9 | Madrid | sí |
| `general.html` | vertical 9:16 | Panel TV General Impulsa (todas las sedes) | no |
| `general-horizontal.html` | horizontal 16:9 | Panel TV General Impulsa (todas las sedes) | no |

- `index.html` y `horizontal.html` son las páginas fuente. `general.html` y `general-horizontal.html` se generan con `python3 build.py` (quita los hitos y reparte las zonas); no se editan a mano.
- `datos.json` son los datos (promociones, Colombia, hitos). Es lo único que cambia en el día a día; las 4 páginas lo leen.
- Cada vez que Diego pasa un acta o un mail, Claude actualiza `datos.json` y lo sube al repositorio.
- Las TV leen `datos.json` cada 30 minutos sin recargar la página (no salen de pantalla completa) y calculan las cuentas atrás de los hitos con la fecha real: los hitos pasados se marcan "hecho" durante 3 días y después desaparecen.
- Pantalla completa: botón ⛶ abajo a la derecha o tecla F.
- Cambios de diseño: primero en `prueba*.html` para verlos en la TV; con el ok de Diego se pasan a las páginas fuente y se ejecuta `build.py`.

## Versión Excel (formato Impulsa)
- `python3 panel_excel.py <Plantilla_Impulsa.xlsx> <salida.xlsx>` genera el mismo panel en Excel (Portada · Panel · Hitos) a partir de `datos.json`. Se regenera con cada actualización de datos si Diego lo pide.

## Avance de obra en la etiqueta

- Las etiquetas verdes de obra ("En obra · 89 %", "T1 en obra · 16 %") se rellenan solas hasta el porcentaje que aparece en el texto de `fase`/`estado`. Basta con actualizar ese texto.

## Enlace a Google Maps (20/11/2026, en los cuatro paneles)
Cada promoción puede llevar en datos.json los campos `maps` (URL de Google Maps) y `maps_precision` (exacta / calle / zona). Los paneles pintan un icono de ubicación junto a la localidad que abre ese enlace en una pestaña nueva. Los paneles horizontales, abiertos en un teléfono, redirigen a su versión vertical.

## Enlaces y orientación automática (20/11/2026)

- Enlaces para compartir (se adaptan solos a la pantalla): General = `general-horizontal.html` · Madrid con hitos = `horizontal.html`. En teléfonos y pantallas verticales abren la versión vertical (`general.html?auto` / `index.html?auto`) y vuelven a la horizontal si la pantalla es apaisada.
- Las versiones verticales abiertas directamente (teles: raíz/`index.html` y `general.html`) quedan fijas; solo cambian si llevan `?auto`.
- El script va al principio del `<head>` de `index.html` y `horizontal.html`; `build.py` lo adapta para las dos páginas generales. No tocar los nombres de archivo: son los enlaces ya enviados.
- Paneles horizontales: las medidas usan `calc(N * var(--u))` con `--u: min(1vh, 0.5625vw)` (no `vh` directo), para que en pantallas menos apaisadas que 16:9 no se corten nombres. En 16:9 o más ancho es idéntico. En móvil no se muestran las horas (decisión 20/11).
- 23/11/2026: alta de Arcosur E-38 (174 viv, oferta aceptada) en Aragón. El panel vertical de Madrid quita solo los hitos más lejanos (mínimo 3) si la lista de promociones no cabe en la tele (`ajustaHitos`).
- 23/11/2026: fecha de entrega y retraso por promoción. En `datos.json`, cada promoción admite `entrega` ("AAAA-MM"), `retraso_meses` (número; si es mayor que 0 se pinta en rojo "Retraso N meses") y `entrega_nota` (texto corto, p. ej. "T1"). Sin `entrega` no se muestra nada. Teles verticales: en el hueco entre nombre y fase; horizontal de Madrid: en la línea de la localidad; horizontal General y móvil: línea propia bajo la localidad.
- 23/11/2026: Colombia se muestra como el resto, ventas sobre viviendas totales (75/278, 31/990), y la cabecera lleva el total de la zona. El campo `pe` de datos.json ya no se usa en pantalla.
- 23/11/2026: paneles de Madrid con "Objetivos semanales" (izquierda / arriba) y "Próximos hitos" (derecha / abajo). Los objetivos salen de `objetivos.lista` en datos.json (ambito, texto y fecha opcional "AAAA-MM-DD" o "AAAA-MM") y se actualizan con cada acta de coordinadores. Un hito con `"objetivo": true` no se pinta en hitos mientras haya objetivos (su fecha va en el objetivo). Mínimo 4 hitos a la vista. Sin `objetivos`, el panel vuelve a mostrar solo hitos. Fechas de entrega en naranja.

## 23/11/2026 · Solo objetivos (en prueba)
- `var SOLO_OBJ` en index.html y horizontal.html: `false` = objetivos + hitos (definitivo actual); `true` = solo objetivos semanales (vertical a 2 columnas, horizontal a toda la columna). regen_prueba.py lo pone a `true` en prueba.html y prueba-horizontal.html. Pasar a definitivo = cambiar a `true` en las dos fuentes, tras ok y auditoría.
- Entrega Catedral · Nova Arcosur: abr 2029 (planificación v4 de 18/11/2026).
- 23/11 11:25: Diego aclara que quería el título "Objetivos" (no quitar hitos). Título cambiado en definitivos; SOLO_OBJ queda en false en todas las páginas (regen_prueba ya no lo activa).
- 23/11 11:47: el bloque "Próximos hitos" pasa a llamarse "Agenda" (Madrid).
- 23/11 11:48: se quita la palabra "Entrega"; queda solo la fecha en naranja (Danubio conserva "T1" porque la fecha es solo de la Torre 1). Cuatro paneles.

## REGLA (Diego, 23/11/2026 11:53): auditoría con cada cambio
Los paneles se consideran definitivos. Cualquier cambio (diseño, texto o dato) va seguido de auditoría antes de darlo por hecho: audE.js (41 pantallas, recortes/solapes/encaje), ob3.js (objetivos y agenda, ≥4 hitos), fun.js (cifras, enlaces, sin datos, 1-dic, naranja), ori4.js (vertical/horizontal) y captura visual revisada. Se informa a Diego del resultado y de los fallos corregidos.
- 23/11 11:55: entregas Arcosur E-38 jul 2029 y Llevant Parc ene 2027 (dato de Diego). Auditado.

## 23/11/2026 12:07 · Logos por zona (solo en prueba)
- Carpeta `logos/` (madrid, aragon, cataluna, andalucia, colombia .png (Colombia = símbolo HC gris-naranja + nombre en gris, compuesto en horizontal a partir de 2.1.png y 1.5.png), 160 px de alto, fondo transparente; origen: Escritorio › LOGOS, solo lectura). regen_prueba.py añade `logoZ()` y el CSS `.zl` a las cuatro prueba*.html. A color por defecto; con `?gris` en la dirección, en gris. En modo oscuro salen en blanco. Auditoría 12:15 (Diego vio fallo): logos alineados en columna (`.zn` min-width 6.5em), tamaños igualados (Solucions 0.92, Colombia 0.84) y `?gris` conservado al redirigir en móvil. Pendiente decisión de Diego (color/gris, Madrid sí/no, Solucions o Fem Ciutat).

## 23/11/2026 12:23 · Logos por zona — DEFINITIVO (a color)
- En las fuentes index.html y horizontal.html (y por build.py en los generales): `logoZ()` + `<i class="zn">` (ancho fijo 6.5em para que todos los logos arranquen en la misma vertical) + `.zl` (alto 1.23em × factor por logo: Solucions 0.92, Colombia 0.84). Modo oscuro: logos en blanco. Si un logo no carga, la cabecera queda como antes (alt vacío).
- Archivos en `logos/` (madrid, aragon, cataluna, andalucia, colombia). Colombia = símbolo HC + nombre en gris. Origen: Escritorio › LOGOS (solo lectura).
- Añadir zona nueva: poner su PNG (160 px de alto, fondo transparente) en `logos/` y añadirla al mapa `M` de `logoZ()` en las dos fuentes.
- Auditoría final 23/11: 42 pantallas de logos + 41 generales + 14 de objetivos/agenda + funcionamiento + orientación + robustez (re-render, sin logos, modo oscuro, zoom 125/150 %): 0 fallos.
- 23/11 13:16: ventas Nova Arcosur 26/95 y Valdecarros 42/52 (dato de Diego). Grupo 448 vendidas. Auditado.
- 23/11 13:24: entrega Sexta Entrada dic 2031 (dato de Diego). Auditado.

## 23/11/2026 13:38 · Barra de ventas con las cifras dentro (solo en prueba)
- Petición de Miguel: vendidas y restantes dentro de la barra, sin el número de la derecha. regen_prueba.py añade `barra()` y el CSS `.pb2` a las cuatro prueba*.html (ocupa las dos columnas, barra + número). Técnica: capa gris con texto oscuro y encima el relleno naranja recortado con el mismo texto en blanco; no usa JS de ajuste. Vendidas a la izquierda, disponibles a la derecha (no se pinta si es 0). La fila de terceros de Sevilla conserva su cifra a la derecha. Pendiente ok de Diego.
- 23/11 13:45: prueba de barras v2 — por defecto vendidas (izq.) y TOTAL (dcha.); con `?quedan` vendidas y las que quedan. Cada cifra va entera de un color (`ajustaBarras()` la recoloca si el borde del naranja la cortaría). Auditado en 52 combinaciones.

## 23/11/2026 13:51 · Barra de ventas con cifras dentro — DEFINITIVO (versión de Miguel)
- En las fuentes index.html y horizontal.html (y generales por build.py, que agranda `.pb2` en el general vertical): `barra()` pinta vendidas (izq.) y las que quedan (dcha.; nada si es 0) dentro de la barra `.pb2`, que ocupa las columnas de barra + número. `ajustaBarras()` (tras cada render, al cargar fuentes y al redimensionar) decide el color de cada cifra y la recoloca si el borde del naranja la cortaría. El número de la derecha (`.pv`) solo lo usa ya la fila de terceros de las páginas de prueba.
- Auditoría: 26 pantallas de barras + cambios de tamaño en caliente + datos cambiados + 41 generales + objetivos/agenda + funcionamiento + robustez + orientación + logos: 0 fallos.
- 25/11 11:53: Cerasus Ahijones pasa de 64 a 77 viviendas con el nuevo proyecto (dato de Diego); vendidas siguen en 63. Grupo 2.290 viviendas (1.022 ESP + 1.268 COL). Auditado: funcionamiento, barras, 41 generales y objetivos/agenda, 0 fallos.

## 25/11/2026 12:07 · Total de viviendas por promoción (solo en prueba)
- Petición de Diego: que se vea el total de viviendas de cada promoción. regen_prueba.py añade «· N viv.» tras la localidad en las cuatro prueba*.html (`.tv`). En las horizontales la línea de localidad va en una sola línea y `ajustaLoc()` reduce la letra (hasta el 78 %) si no cabe; sin esto, «Cerdanyola del Vallès · 125 viv.» saltaba a dos líneas y la columna de Cataluña se salía por abajo. Auditado: 20 pantallas horizontales + 41 generales + barras + cambio de tamaño. Pendiente ok de Diego.
- 25/11 12:25: Diego no localizaba el total (iba en gris, igual que la localidad) → el total va ahora en negrita y color oscuro («· **77 viv.**»). Auditado de nuevo, 0 fallos. Sigue solo en prueba.

## 25/11/2026 12:34 · Total de viviendas por promoción — DEFINITIVO
- Ok de Diego. En las fuentes index.html y horizontal.html (y generales por build.py): `fila()` añade tras la localidad `<i class="tv"> · <b>N viv.</b></i>` (negrita, color `--fg`). En horizontal.html la localidad va en una sola línea (`.pn .pl` nowrap) y `ajustaLoc()` reduce la letra hasta el 78 % si no cabe (tras cada render, al cargar fuentes y al redimensionar). regen_prueba.py ya no añade nada de esto: las prueba*.html vuelven a ser definitivas + fila de terceros de Sevilla.
- Auditoría: 20 pantallas horizontales (1024 a 4K) sin cortes ni desbordes, 7 verticales/móvil/tablet, funcionamiento, barras, 41 generales, objetivos/agenda, cambio de tamaño, robustez, logos y orientación: 0 fallos. (so.js es una prueba obsoleta del experimento «solo objetivos»; falla igual antes y después.)

## 25/11/2026 15:00 · Acta de coordinadores 25/11 (borrador de Virginia, cifras confirmadas por Diego)
- Ventas: Catedral 27/95, Valdecarros 41/52, Cerasus Ahijones 64/77. Grupo 449 vendidas (343 ESP + 106 COL).
- Objetivos (7): entra «Brunete Lote 3 · nuevo anteproyecto con ampliación de viviendas»; fuente Acta 25/11.
- Hitos nuevos: 26/11 visita CFO RU1, 27/11 Avintia, 30/11 CBRE financiación AyD, 1/12 Heraldo, 31/12 licencia Brunete, 14/01/27 reserva nombre Sakura Ahijones.
- horizontal.html: con 7 objetivos la agenda se salía por abajo (cortaba «Hecho esta semana»). `ajustaLat()` ahora, si tras compactar sigue sin caber, quita la línea «Hecho esta semana» y después baja hasta 3 hitos. Auditado: funcionamiento, barras, generales, objetivos/agenda en 14 tamaños, cambio de tamaño, robustez, logos y orientación: 0 fallos.
- 26/11/2026 14:20: acta definitiva de coordinadores 25/11 → 8 objetivos (nuevo: Getafe NB43, compra de 1 garaje + obras para la primera ocupación; Los Molinos II añade "contrato CEOS"). Con 8 objetivos el vertical de Madrid se pasaba 5 px: `ajustaHitos` añade `body.cmpv` (filas de objetivos algo más juntas) solo si sigue sin caber tras quitar hitos. El horizontal de Madrid queda con 3 fechas de agenda en 16:9 (reserva ya prevista en `ajustaLat`). Auditado: 0 fallos.
- 30/11/2026: Rivas RU1 obra al 95 % (dato de Virginia Molinero, 95,01 %). Auditado.
- 02/12/2026: Danubio, obra Torre 1 al 18 % (informe técnico de noviembre, corte 30/11). Auditado.

## 03/12/2026 · Acta de coordinadores 02/12
- Ventas: Catedral 28/95, Valdecarros 42/52. Grupo 451 vendidas (345 ESP + 106 COL).
- Objetivos (8): sale «Valdecarros · pagar el 20 %» (pago a Azora realizado) y entra «Ahijones · formalizar la escisión y constituir la nueva cooperativa» (ene 2027); Los Molinos II pasa a «financiación + contrato CEOS + inicio de obras» (8 ene); NB43 añade «acuerdo garaje 1». Fuente: Acta 02/12.
- Agenda: CFO RU1 3 dic; visitas de cortesía RU1 21-22 dic; avales RU2 24 dic; reunión Neinor 15 dic; licencia Molinos II recibida 30 nov e inicio de obra 8 ene; depósitos notariales (Molinos II 18/5/27, Valdecarros 28/5/27, Montecillos 25/6/27, Ahijones 30/7/27); informe anual y vacaciones pendientes 31 ene.
- Del acta de Madrid no se toma nada de Colombia.
- Auditoría: fun, ob3, audE, rob, br4, lzd, ori4 y rs, 0 fallos, más captura revisada. El objetivo de NB43 se acortó para que el vertical de 720x1280 no desbordara 7 px.
- 09/12/2026: acta de coordinadores 09/12. Valdecarros 43/52 (grupo 452 vendidas); Arcosur E-38 pasa a "En negociación" (Sacyr ha recibido otra oferta); objetivo e inicio de obra de Los Molinos II al 11/01/2027; agenda: reunión Avintia 10/12, acta de recepción RU1 14/12, firma de poderes 14/12, venta de garajes 17/12, asamblea Junta de Compensación de Arcosur 21/12, visitas de cortesía 21, 22 y 28/12, no laborables 24 y 31/12. Auditado (12 pantallas, 0 fallos).
- 09/12/2026 14:17: Rivas RU1 39/39, todas vendidas (dato de Diego). Grupo 453 vendidas. Auditado.

- 10/12/2026: Brunete Lote 3 pasa de 108 a 105 viviendas (dato confirmado por Diego: el proyecto ampliado es de 105). Total grupo 2.287.
- 10/12/2026 11:23: avance de obra (dato de Francisco): Rivas RU1 100 % (antes 95), Los Molinos I 32,61 % (antes 29,5), Los Montecillos 6,38 % (antes 3,7).
