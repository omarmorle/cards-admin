# cards-admin — panel y API para EDOMEXBOT

Panel web + API para gestionar las cartas del bot de WhatsApp. **No está
desplegado en tu VM**: esto es el código listo para que tú lo despliegues
en Portainer cuando quieras.

## ¿Qué es?

El bot ya no sortea cartas quemadas en el código de n8n. Ahora las cartas
viven en una base (Postgres o un archivo JSON) y tú las gestionas desde
una web. El sistema es **abstracto**: no está atado a la Liga MX.

- **Serie** = una colección. Ej.: *Liga MX - Apertura 2026*, *Luchadores de México*.
- **Carta** = la plantilla. Nombre, equipo/grupo, posición/rol, rareza, imagen y su máximo de copias.
- **Copia** = el ejemplar que le toca a alguien. Tiene su **Serie n/m**.
- **Drop** = la carta que salió en un `!roll` y está esperando `!claim`.
- **Usuario / Transacción** = quién tiene qué, y el historial de claims.

## ¿Cómo funciona Serie n/m?

Cada carta tiene un máximo de copias `m` que tú defines al crearla
(un común puede ser 500, un épico 25). Al sortear se reserva un número
`n` **al azar** entre los libres de esa carta (de 1 a `m`, sin repetir
los que ya tienen copia o están en un drop pendiente). El número bajo
sigue siendo más cotizado, pero ya no sale en orden: la primera copia
puede ser 7/25 y la segunda 2/25.

El número se reserva en el `!roll`, no en el `!claim`, para que dos
rolls seguidos no repitan el mismo número. Si ya no quedan números
libres, esa carta está agotada y no sale.

## Código único de cada copia

Cada copia tiene un **código único** en todo el juego, corto y legible,
que se forma pegando cuatro partes **sin separadores ni ceros**:

```
{series_code: 3 letras}{card_code: 3 letras}{global_n}{serial_n}
```

- `series_code` — código de la serie, **exactamente 3 letras** (ej.
  `LMX` = Liga MX, `PRU` = Pruebas).
- `card_code` — código de la carta, **exactamente 3 letras** (ej. `VEG` =
  Alexis Vega, `MUS` = Muse).
- `global_n` — el **consecutivo global**: cada copia emitida en TODO el
  juego lleva el siguiente número (1, 2, 3…), sin importar la serie.
  Nunca se reutiliza: si el drop vence o la copia se desecha, ese número
  queda quemado (con hueco). Se reserva en el `!roll` y el `!claim` lo
  copia del drop a la copia.
- `serial_n` — el `n` de la Serie n/m de esa carta.

Ejemplos:

| Carta | Serie | Global | Código |
|---|---|---|---|
| Alexis Vega | 3/10 | 42 | `LMXVEG423` |
| Muse | 1/25 | 1 | `PRUMUS11` |
| Sergio Canales | 11/20 | 7 | `LMXCAN711` |

El código **se guarda en la base** (`copies.code` y `drops.code`) al
crear el registro. No lleva índice UNIQUE: sin separadores ni ceros dos
copias distintas podrían en teoría producir el mismo string corto (ej.
global 42/n 3 vs global 4/n 23); la identidad verdadera sigue siendo el
`global_n` (único, secuencia que nunca reutiliza) más el índice único
`(card_id, serial_n)`. El código es la forma corta de mostrarla y
buscarla: al buscar por código, si hubiera más de una coincidencia se
queda la de mayor `serial_n` (mismo desempate que al buscar por nombre).

**Códigos de serie y carta:** cada serie tiene su `code` (único en todo
el juego) y cada carta su `code` (único dentro de su serie). Al crear o
actualizar, el código debe tener **exactamente 3 letras (A-Z)**; si se
deja vacío, se genera solo:

- Serie: iniciales de las palabras; las siglas en mayúsculas aportan
  todas sus letras; si es una sola palabra, sus 3 primeras letras; si
  faltan letras se rellena con X; se trunca a 3 (ej. "Liga MX" → `LMX`,
  "Pruebas" → `PRU`, "Luchadores de México" → `LDM`).
- Carta: primeras 3 letras de la última palabra del nombre en mayúsculas
  sin acentos; si la palabra tiene menos de 3 letras se rellena con X
  (ej. "Alexis Vega" → `VEG`, "Omar Moreno" → `MOR`, "Muse" → `MUS`,
  "Henry Martín" → `MAR`).
- Si se escribe un código, se normaliza a mayúsculas sin acentos ni
  espacios (ej. `lmx` → `LMX`). Si no tiene 3 letras o tiene números,
  la API devuelve error 400. Si se intenta repetir un código (misma
  serie, o misma serie para una carta), la API también devuelve 400.

**Backfill para series/cartas que ya existen sin código** (las filas
viejas quedan con `code` NULL y el código de la copia se calcula igual
con fallback desde el nombre, así que nada se rompe; pero conviene
rellenarlos). En la consola de `postgres_evo` (o en el panel, editando
cada serie/carta y guardando):

```sql
UPDATE series SET code='LMX' WHERE slug='liga-mx-apertura-2026' AND code IS NULL;
UPDATE series SET code='PRU' WHERE name='Pruebas' AND code IS NULL;
UPDATE cards SET code='VEG' WHERE name='Alexis Vega' AND code IS NULL;
UPDATE cards SET code='CAN' WHERE name='Sergio Canales' AND code IS NULL;
UPDATE cards SET code='MOR' WHERE name='Omar Moreno' AND code IS NULL;
UPDATE cards SET code='MUS' WHERE name='Muse' AND code IS NULL;
```

**Dónde se ve el código:** en el texto del `!roll` y del `!claim`, en
las respuestas de `!gift`, `!trade` y `!scrap`, en el `!inv`, en la
tabla de Copias del panel, en el inventario de cada usuario y en la
página pública de inventario. La API
también lo devuelve: `POST /api/public/roll` trae `code` y `global_n`,
y las copias enriquecidas (`claim`, `gift`, `scrap`, `trade`,
`inventory`, lista de Copias) traen el campo `code`.

### Página pública de inventario

Cada persona puede ver su inventario completo en un link personal:

`https://inventario.omarmoreno.dev/inv/5215500000001`

Es una página pública por diseño (el link es para compartirse). La
sirve el mismo contenedor de cards-admin, así que funciona tanto en
`inventario.omarmoreno.dev` como en `admin.omarmoreno.dev` (el host
canónico para compartir es `inventario`). Las fotos son URLs relativas
(`/uploads/...`), así cargan igual en ambos hosts. Es responsive
(mobile-first) y permite ordenar el inventario y paginarlo (12 cartas
por página).

- `GET /inv/:phone` → la página (el teléfono también se puede pasar
  como `?phone=`).
- `GET /api/inv/:phone` → el inventario en JSON, **sin `x-api-key`**
  (público por diseño). Devuelve `{ user: { phone, display_name },
  copies, url }` donde `url` es el link canónico para compartir.
  Acepta los mismos parámetros `?sort=&page=&limit=` que el inventario
  con llave.

El teléfono se acepta con solo dígitos (`5215500000001`) o con el JID
completo de WhatsApp (`5215500000001@s.whatsapp.net`): en la base se
guarda el JID completo, pero la búsqueda acepta ambas formas y devuelve
lo mismo. El bot (n8n) sigue llamando con el JID completo.

### Manejo de copias y usuarios desde el panel

En la tabla de **Copias emitidas** cada copia tiene dos botones:

- **Transferir** — pide el teléfono del nuevo dueño y mueve la copia
  (si el teléfono no existe como usuario, se crea solo con su teléfono
  como nombre). Queda registrada como una transacción `trade` del dueño
  anterior al nuevo. No se puede transferir a uno mismo.
- **Eliminar** — borra la copia (pide confirmación). El historial de
  transacciones se conserva, pero sus `copy_id` quedan en NULL.

En la lista de **Usuarios** cada usuario tiene el botón **Renombrar**
para cambiar su `display_name`.

Endpoints (sesión de admin):

- `POST /api/admin/copies/:id/transfer` `{ to_phone }` → la copia
  enriquecida (con su `code`). Errores: teléfono inválido o mismo dueño
  → 400; copia inexistente → 404.
- `DELETE /api/admin/copies/:id` → `{ ok: true }`. Copia inexistente
  → 404.
- `PUT /api/admin/users/:phone` `{ display_name }` → el usuario
  actualizado. Nombre vacío → 400; usuario inexistente → 404.

### Recompensas diarias (base lista, sin comando todavía)

La tabla `users` ya tiene la columna `last_daily_at` (TIMESTAMPTZ,
NULL = nunca ha reclamado). Todavía **no hay endpoint ni comando**
`!daily`: es solo la base para agregarlo en el futuro. Un futuro
`!daily` leería ese campo y, si ya pasaron 24 h (o es otro día
calendario, según se defina), daría la recompensa y actualizaría
`last_daily_at` a ahora.

## Rareza y sorteo

Pesos base del sorteo (se renormalizan entre las rarezas que sí tengan
cartas disponibles y sin agotar):

| Rareza | Peso |
|---|---|
| Común | 50 |
| Raro | 33 |
| Épico | 15 |
| Legendario | 2 |

Con solo Común/Raro/Épico queda 50 / 33 / 17, como el deck actual de n8n.
Primero se sortea la rareza con esos pesos y luego una carta al azar de
esa rareza. Un drop vive **40 segundos**: si nadie escribe `!claim` en ese
tiempo, vence y su número vuelve a estar disponible. El reclamo puede ser
el drop más reciente del grupo (`!claim` a secas), una carta concreta por
su código (`!claim LMXVEG423`) o reaccionando al mensaje del roll (n8n
anota el ID de ese mensaje en el drop y el `!claim` lo busca por él). El
cableado de esas dos formas en n8n es trabajo aparte: la API ya las
soporta, pero el flujo todavía no las usa.

## Datos de ejemplo

Al arrancar con la base vacía se siembran solos:

- **Liga MX - Apertura 2026**: Henry Martín (Épico, 25), Sergio Canales
  (Épico, 25), Gignac (Raro, 100), Alexis Vega (Raro, 100), Malagón
  (Común, 500), Chiquete (Común, 500). Sin imagen todavía: tú subes las
  imágenes anime después.
- **Luchadores de México** (ejemplo): El Santo (Épico, 25), Blue Demon
  (Raro, 100), Mil Máscaras (Común, 500).

## Cómo desplegarlo en Portainer

1. Sube esta carpeta a un repo de GitHub (o copia los archivos en el
   stack). En Portainer: **Stacks → Add stack → nombre `cards-admin`**,
   pega el `docker-compose.yml` o elige el repo.
2. Antes de desplegar, cambia en el compose: `ADMIN_PASSWORD` y `API_KEY`.
   Deja `DATABASE_URL` comentado al inicio: así arranca en modo JSON y
   puedes probar el panel sin tocar Postgres.
3. Deploy. Entra al panel por `http://<tu-VM>:3000` o por el hostname
   que le pongas en Cloudflare (paso 4).
4. **Cloudflare Tunnel** (el mismo que ya usas): en el panel de
   Cloudflare añade un hostname, por ejemplo `admin.omarmoreno.dev`,
   apuntando a `http://cards-admin:3000` (o a `http://<IP-de-la-VM>:3000`).
   Con eso el panel queda con HTTPS y sin exponer puertos extra.

## Cómo conectar Postgres (base de datos real)

Hasta ahora el panel corría en **modo JSON** (un archivo
`cards-data.json`). Para pasarlo a **Postgres real** hay que migrar los
datos que ya existen, porque JSON y Postgres no comparten nada.

### Migrar de JSON a Postgres

El script `scripts/migrate.js` copia el JSON completo a Postgres con el
estado exacto (mismos ids, fechas, series, cartas, copias, usuarios,
drops y transacciones). También **crea la base de datos `cards_admin`**
si no existe, separada de la de Evolution API.

**Orden recomendado** (en producción, en Portainer):

1. En el stack `cards-admin` define la variable:
   `DATABASE_URL=postgres://USUARIO:CONTRASENA@postgres_evo:5432/cards_admin`
   con el usuario y la contraseña de `postgres_evo` (del stack
   whatsapp-bot). La BD `cards_admin` no tiene que existir: la crea el
   script. **No** pongas la contraseña en el `docker-compose.yml`.
2. Despliega el stack con el código nuevo (que ya incluye
   `scripts/migrate.js`).
3. Antes de arrancar con `DATABASE_URL`, abre la consola del contenedor
   en Portainer (**Containers → cards-admin → Exec**) y corre:
   ```bash
   DATABASE_URL=postgres://USUARIO:CONTRASENA@postgres_evo:5432/cards_admin DATA_DIR=/data npm run migrate
   ```
   El script crea la BD, aplica `schema.sql` y copia el JSON. Al final
   verifica que los conteos coincidan y te lo muestra.
4. Reinicia el contenedor. Al arrancar con `DATABASE_URL`, la app usa
   Postgres. El archivo JSON queda intacto como respaldo.

**Si el servidor ya arrancó antes con `DATABASE_URL` y se sembró solo:**
al arrancar en modo Postgres con la BD vacía, la app siembra las 2
series y 9 cartas de ejemplo. En ese caso la migración se negaría para
no duplicar. Corre entonces con el flag `--reset-catalog`, que vacía
las 6 tablas antes de insertar el JSON:
```bash
DATABASE_URL=... DATA_DIR=/data node scripts/migrate.js --reset-catalog
```

**Si no hay JSON que migrar** (instalación nueva): la app crea las
tablas sola, pero **no crea la base de datos**. Primero crea la BD y el
esquema con el script en modo vacío y luego arranca (ahí sí siembra
solos los datos de ejemplo):
```bash
DATABASE_URL=postgres://USUARIO:CONTRASENA@postgres_evo:5432/cards_admin npm run migrate --init-empty
```

**Volver a JSON:** quita `DATABASE_URL` y reinicia. El modo JSON sigue
funcionando como antes (fallback). Ojo: los datos de Postgres no vuelven
solos al JSON; habría que exportar el catálogo desde el panel.

## Paginación

Las listas del panel (cartas, copias y usuarios) paginan de **20 en 20**.
La API acepta `?page=N&limit=M` (límite máximo 100 por página):

```bash
GET /api/admin/cards?page=2&limit=20
GET /api/admin/copies?page=1&limit=20&search=canales
GET /api/admin/users?page=1&limit=20
```

Respuesta:
```json
{ "items": [ ... ], "page": 2, "limit": 20, "total": 35, "pages": 2 }
```

Sin `page` ni `limit` la API devuelve el arreglo completo como antes
(compatibilidad: así la siguen usando el sorteo y la API pública).

## Importar cartas desde CSV

En el panel, sección **Importar cartas desde CSV**: elige la serie
destino, sube el `.csv`, revisa la **vista previa** y confirma.

Formato (primera fila = encabezados):

```csv
name,code,team_or_group,position_or_role,rarity,max_copies,image_url,value
Henry Martín,MAR,América,Delantero,Épico,25,,100
Luis Malagón,MAL,América,Portero,Común,500,,10
```

- Columnas: `name` (obligatoria), `code` (opcional: si se deja vacía,
  el código se genera solo), `team_or_group`,
  `position_or_role`, `rarity`, `max_copies`, `image_url`, `value`.
- `rarity` debe ser `Común`, `Raro`, `Épico` o `Legendario`
  (si se deja vacía, queda `Común`). `max_copies` debe ser mayor que 0.
- Los valores con comas van entre comillas: `"Pérez, Juan"`.
- El panel tiene un botón **Descargar plantilla CSV** con el formato.
- Al importar, el servidor valida cada fila con las mismas reglas que
  al crear una carta a mano y te reporta cuántas se importaron y cuáles
  fallaron, con el número de fila y el motivo
  (ej. `Fila 26 (Carta Mala): Rareza inválida…`). Máximo 500 por vez.
- Endpoint (por si lo quieres usar directo):
  `POST /api/admin/import-cards` con `{ series_id, cards: [...] }` y
  sesión de admin.

## Lo que todavía tienes que hacer tú

- [ ] Desplegar el stack en Portainer y poner tu `ADMIN_PASSWORD` y `API_KEY`.
- [ ] Añadir el hostname en Cloudflare Tunnel (ej. `admin.omarmoreno.dev`).
- [ ] Migrar a Postgres con `scripts/migrate.js` (ver arriba) cuando
      quieras dejar el JSON.
- [ ] Subir las imágenes anime de las cartas (sin escudos ni logos).
- [ ] Cambiar en n8n el `!roll` quemado por la llamada a `/api/public/roll` y el `!claim` por `/api/public/claim` (ver `n8n/roll-claim-notes.md`).
- [ ] Probar `!roll` y `!claim` en un grupo de prueba antes de usarlo en serio.

## Imágenes

- En la ficha de cada carta puedes pegar una URL de imagen o **subir**
  un archivo (jpg/png/webp, máx. 5 MB). Se guarda en `/data/uploads` y
  se sirve en `/uploads/<archivo>`.
- Las imágenes **no** van dentro de la base: solo se guarda su URL.
- En el despliegue real las imágenes viven en el volumen
  `cards-admin-data`, así que sobreviven a reinicios. Para mandar la
  carta por WhatsApp, n8n usa esa URL con el endpoint de imagen de
  Evolution (ver `n8n/roll-claim-notes.md`).

## Cómo n8n usa la API pública

Todas las rutas `/api/public/*` llevan la cabecera `x-api-key: <API_KEY>`.
Ver el detalle y los nodos en `n8n/roll-claim-notes.md`. Resumen:

- `POST /api/public/roll` `{series_id?, group_jid, rolled_by_phone}` →
  devuelve `drop_id`, la carta, `serie: "n/m"`, el `code` de la copia
  (ej. `LMXVEG423`), su `global_n` y el texto listo para mandar al grupo.
- `POST /api/public/claim` `{drop_id, phone, display_name}` → el primer
  claim gana; el segundo recibe error 409. La copia devuelta trae su
  `code`.
- `POST /api/public/gift` `{copy_id, from_phone, to_phone, to_display_name?}` →
  regala una copia a otro usuario. Valida: campos faltantes → 400, regalo
  a uno mismo → 400, copia inexistente → 404, la copia no es de
  `from_phone` → 409, copia desechada (`scrapped`) → 409. Crea el usuario
  receptor si no existe, cambia el dueño, pone `status: 'gifted'` y registra
  una transacción `gift`. Devuelve `{ copy, card, serie: "n/m" }` con la
  copia enriquecida igual que el claim.
- `POST /api/public/scrap` `{copy_id, phone}` → desecha una copia tuya.
  Valida: campos faltantes → 400, copia inexistente → 404, la copia no es
  de `phone` → 409, ya desechada → 409. Pone `status: 'scrapped'` (la copia
  queda en la base como historial, ya no sale en el inventario) y registra
  una transacción `scrap`. Devuelve `{ copy, card, serie: "n/m" }`.
- `POST /api/public/trade` `{copy_id_a, phone_a, copy_id_b, phone_b, to_display_name_a?, to_display_name_b?}` →
  intercambio directo 1x1: A le da su copia a B y B le da la suya a A.
  Valida: campos faltantes → 400, intercambio contigo mismo → 400, copia
  inexistente → 404, dueño equivocado → 409, copia desechada → 409. Ambas
  copias quedan con `status: 'traded'` y se registran dos transacciones
  `trade` (una por copia). Devuelve `{ copy_a, copy_b, card_a, card_b }`.
- `GET /api/public/inventory?phone=...` → copias de ese usuario con su Serie n/m y su `code`.
  Orden opcional `?sort=`: `rarity` (default, Legendario > Épico > Raro
  > Común, desempate por fecha de reclamo), `series` (nombre de serie,
  desempate rareza), `name` (nombre de carta), `recent` (más recientes)
  o `code` (por código). Paginado opcional `?page=&limit=`: sin ellos
  devuelve TODO como siempre; con ellos devuelve solo la página y
  agrega `total`, `page`, `limit` y `pages`. Cada item trae nombre de
  carta, `team_or_group`, rareza, `image_url` (relativa, ej.
  `/uploads/x.webp`), Serie n/m, `global_n`, `code`, `claimed_at` y
  nombre, slug e id de la serie.
- `GET /api/inv/:phone` → lo mismo que el anterior, **sin `x-api-key`**,
  más `{ user: { phone, display_name } }` y el link canónico `url`
  (`https://inventario.omarmoreno.dev/inv/<teléfono>`). Es lo que usa
  la página pública `/inv/:phone`.
- `GET /api/public/pending-drop?group_jid=...` → `{ drop }` con el drop
  pendiente más reciente de ese grupo (enriquecido con carta, `code`,
  `serie: "n/m"`, `global_n` y `expires_at`) o `{ drop: null }` si no
  hay ninguno vigente. Sirve para que el `!claim` busque el drop
  directo en la BD en vez de depender de los datos estáticos de n8n.
  Falta `group_jid` → 400. Con `?code=LMXVEG423` devuelve solo el drop
  pendiente con ese código (normalizado, sin importar mayúsculas o
  espacios) y con `?message_id=...` solo el drop enviado con ese
  mensaje de WhatsApp; en ambos casos se exige el mismo grupo. Sin
  filtros devuelve el más reciente del grupo.
- `POST /api/public/drop-message` `{ drop_id, message_id }` → anota el
  ID del mensaje de WhatsApp con el que se envió el roll (lo llama n8n
  justo después de enviarlo). 404 si el drop no existe, 409 si ya no
  está pendiente.
- `GET /api/public/series` y `GET /api/public/cards?series_id=&rarity=` → catálogo (series y cartas traen su `code`).

### Qué significa `copies.status`

El `status` de una copia dice **cómo llegó a su dueño actual**:

- `owned` — reclamada directo con `!claim`.
- `gifted` — llegó por regalo (`!gift`).
- `traded` — llegó por intercambio (`!trade`).
- `scrapped` — desechada (`!scrap`); no se puede regalar ni intercambiar.

El inventario (`/api/public/inventory`) muestra las copias del teléfono
**excepto las desechadas**: una carta con `status: 'scrapped'` ya no es
parte del inventario (sigue en la base como historial). El panel admin
sí las sigue viendo en la lista de Copias.

## Probarlo en local (sin Docker)

```bash
npm install
PORT=3100 DATA_DIR=/tmp/cards-admin-test ADMIN_PASSWORD=admin123 API_KEY=test-key node server.js
# Panel: http://localhost:3100  (admin / admin123)
# Salud: curl http://localhost:3100/api/health
```

Probar la migración a Postgres en local (con un Postgres corriendo en
tu máquina):

```bash
DATABASE_URL=postgres://usuario:contrasena@localhost:5432/cards_admin DATA_DIR=/tmp/cards-admin-test npm run migrate
# Arrancar en modo Postgres:
DATABASE_URL=postgres://usuario:contrasena@localhost:5432/cards_admin PORT=3100 DATA_DIR=/tmp/cards-admin-test ADMIN_PASSWORD=admin123 API_KEY=test-key node server.js
```
