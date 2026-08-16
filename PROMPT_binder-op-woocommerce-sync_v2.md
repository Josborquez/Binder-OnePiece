# Prompt: Extender Binder OP con grilla de selección y sync a WooCommerce (onplay.cl)

> **Cómo usar este prompt:** pégalo en Claude Code desde la raíz del repo del Binder OP. Antes de empezar, asegúrate de haber leído `CLAUDE.md` del repo. Todas las decisiones de diseño están cerradas en este documento.
>
> **Versión v4** — añade deep-link al sitio oficial (`https://en.onepiece-cardgame.com/cardlist/?series=<series_id>`) tras sincronizar cartas de un set, para abrir el listado oficial filtrado y comparar/auditar. Requiere capturar el `series_id` del dropdown del scraper, que actualmente se descarta.
>
> **Base v3** — alineada con el shape real de `db.json` y con el estado del repo tras los commits `31c50b2`, `4d7e2c1`, `6184b14`, `67d64fc`, `c419cbe`, `f91f78e`, `a90d59b`, `3487964` (scrape async, CORS por whitelist, `VITE_API_URL`, estados error/empty, botón "Actualizar catálogo", endpoint `/api/sync-batch`, panel de selección con sync UI, `.env` ignorado).

---

## Contexto

Trabajas en el repo **Binder OP**, una app que cataloga cartas de One Piece TCG scrapeadas desde https://en.onepiece-cardgame.com/cardlist/.

Estado actual confirmado por inspección:

- `server/` — Express 5 + Puppeteer 24, persiste en `server/data/db.json` (4.371 cartas a la fecha de v3, 52 sets), sirve imágenes desde `server/public/images/cards/`. Endpoints actuales:
  - `GET /api/cards` — devuelve el array completo. Si la BD no existe lanza scrape en background y responde **202** con `{ message, job, statusUrl }`.
  - `POST /api/cards/refresh` — fuerza un scrape. Responde 202 si arranca, 409 si ya hay uno corriendo.
  - `GET /api/refresh/status` — estado del job (`idle | running | completed | failed`).
  - `GET /images/cards/<file>` — estáticos.
  - CORS por whitelist via env `CORS_ORIGINS` (CSV). Sin var = modo dev permisivo. Puerto via `PORT`.
- `client/` — React 19 + Vite 7 + Tailwind 3.4. Hook `useCards.js` carga el array completo y filtra en memoria por texto, set, colors, types, blockIcons. Paginación fija `ITEMS_PER_PAGE = 24`. Polling de scrape cada 5s vía `getRefreshStatus`. Botón "Actualizar catálogo" en el `Navbar`. URL del backend en `client/src/config.js` (`VITE_API_URL`, helper `buildImageUrl`).
- **Sin tests, sin CI.** No introduzcas frameworks de test aquí.

Existe un repo hermano **onplay-manager** (https://github.com/Josborquez/onplay-manager) que importa CSVs de Magic a WooCommerce de onplay.cl. Vamos a portar esa lógica de sync **adaptada a One Piece** dentro del Binder OP.

## Objetivo

Convertir el Binder OP en una herramienta de **publicación masiva de cartas a WooCommerce**, en este orden de prioridad:

1. **MVP (P1):** Grilla de selección + sync directo a WooCommerce.
2. **P1.5 (deep-link al sitio oficial):** tras un sync exitoso, ofrecer abrir el listado oficial filtrado por la(s) serie(s) involucrada(s) en una pestaña nueva, para auditar visualmente que las cartas publicadas coinciden con el catálogo de Bandai. URL a usar: `https://en.onepiece-cardgame.com/cardlist/?series=<series_id>`. También accesible desde el filtro de set en el binder, sin necesidad de sincronizar.
3. **P2:** Edición masiva (multiplicador de precios, bulk set de cantidad).
4. **P3:** Export CSV (fallback offline).
5. **Fuera de alcance:** variantes foil/normal y condiciones múltiples. Hardcodear `condition=NM`, `language=EN`, sin override en UI. `is_alt_art` se deriva del filename.

---

## Realidad de la BD (validada por inspección — Fase 0)

Cada registro en `db.json` tiene **exactamente estos 10 campos**:

```json
{
  "uuid": "EB04-001",
  "name": "Jewelry Bonney",
  "rarity": "L",
  "card_type": "LEADER",
  "color": "Red/Yellow",
  "power": "5000",
  "counter": "-",
  "block_icon": "4",
  "set_name": "BOOSTER PACK -ADVENTURE ON KAMI'S ISLAND- [OP15-EB04]",
  "image": "/images/cards/EB04-001.png"
}
```

**Hechos clave que condicionan el diseño:**

1. **`uuid` ES el card number** (formato `EB04-001`, `OP15-001`, `P-044`, `PRB02-001`). No hay un UUID externo distinto.
2. **No existe campo `officialFileName`** — el scraper lo borra. El filename real se extrae de `card.image`: `card.image.split('/').pop()` → `EB04-001.png`.
3. **Cada aparición de una carta es un registro independiente.** Una misma carta `EB01-009` puede aparecer 3 veces:
   - En PRB-02 con `image: EB01-009_p1.png`
   - En PRB-02 con `image: EB01-009_r1.png`
   - En EB-01 con `image: EB01-009.png`
   
   No hay arrays `printings` ni `sets`. **Identidad de producto = filename completo.** 590 uuids aparecen en >1 set distinto.
4. **Sufijos de filename:**
   - `_pN` (parallels/alt-art): 1.512 archivos
   - `_rN` (variante reissue/reprint): 362 archivos
   - sin sufijo (versión "plana"): 2.497 archivos
5. **Inconsistencias conocidas:**
   - `card_type` aparece como `'CHARACTER'` y `'Character'` mezclados (defaults del recovery).
   - `rarity` incluye `'SP CARD'` (con espacio) y `undefined` además de los 8 códigos esperados.
   - `block_icon` es siempre string (`"0"`, `"2"`, `"4"`).
   - `power`/`counter` pueden ser `"-"`.
6. **OP15-EB04 ya está en la BD** (196 cartas, ej. `EB04-001 Jewelry Bonney`). Si no aparece en el cliente, es caché — un refresh del navegador o del filtro lo muestra.
7. **`series_id` no está en `db.json`.** El sitio oficial usa un id numérico interno por set (ej. `series=569115` para ADVENTURE ON KAMI'S ISLAND) que viene en el `value` de cada `<option>` del `<select name="series">`. El scraper actual lo lee (`officialScraper.js:46-52`) pero **lo descarta** después de iterar. Para v4 hay que persistirlo. Decisión: **guardarlo en un archivo separado `server/data/sets.json`** para no migrar las 4.371 cartas existentes.

---

## Decisiones cerradas

### Repo y stack
- **Repo:** extender Binder OP (no crear nuevo).
- **Server en CommonJS**, **client en ESM** (no mezclar).
- **Tailwind only** en el cliente, sin CSS custom.
- Nombres en español en lógica de negocio (consistente con onplay-manager): `productos`, `precio`, `categoria`, `obtenerIdCategoria`.

### Precio e idioma
- Precio: **manual en CLP por carta**. Sin sugerencia automática en MVP.
- Idioma/Condición: `EN` y `NM` hardcoded. **No exponer en UI.**

### Identidad de carta y SKU

**Cada registro de `db.json` es un producto WooCommerce distinto.** El identificador estable y único es el **filename** (no el `uuid`, porque hay reprints).

**Helper compartido (server y client):**

```js
// utils/cardId.js
function getFileName(card) {
  if (!card?.image) throw new Error('Card without image');
  return card.image.split('/').pop(); // "EB04-001.png", "EB01-009_p1.png"
}

function getFileBase(card) {
  return getFileName(card).replace(/\.[a-z]+$/i, ''); // "EB04-001", "EB01-009_p1"
}
```

**Patrón de SKU:** `OP-{FILEBASE_NORMALIZADO}` donde se normaliza `_p1` → `-P1` y `_r1` → `-R1`.

```js
// utils/skuBuilder.js
function buildSku(card) {
  const base = getFileBase(card); // ej. "EB01-009_p1"
  const normalized = base
    .replace(/_p(\d+)$/i, '-P$1')
    .replace(/_r(\d+)$/i, '-R$1');
  return `OP-${normalized.toUpperCase()}`;
}
```

Ejemplos:

| `card.image` | SKU resultante | `_is_alt_art` |
|---|---|---|
| `/images/cards/EB04-001.png` | `OP-EB04-001` | `no` |
| `/images/cards/OP15-001.png` | `OP-OP15-001` | `no` |
| `/images/cards/OP01-001.png` | `OP-OP01-001` | `no` |
| `/images/cards/OP01-001_p1.png` | `OP-OP01-001-P1` | `yes` |
| `/images/cards/EB01-009_r1.png` | `OP-EB01-009-R1` | `yes` |
| `/images/cards/ST01-001.png` | `OP-ST01-001` | `no` |
| `/images/cards/EB01-001.png` | `OP-EB01-001` | `no` |
| `/images/cards/P-044.png` | `OP-P-044` | `no` |
| `/images/cards/PRB02-001_p1.png` | `OP-PRB02-001-P1` | `yes` |

**Detección de alt-art:** `is_alt_art === "yes"` si el filename tiene sufijo `_p[0-9]+` **o** `_r[0-9]+` antes de la extensión. Tanto `_p` como `_r` son variantes que el sitio oficial publica con arte/tratamiento distinto.

### Categorías en WooCommerce: **3 niveles**

Estructura jerárquica:

```
One Piece TCG
├── Booster Packs
│   ├── -ROMANCE DAWN- [OP-01]
│   ├── -PARAMOUNT WAR- [OP-02]
│   └── -ADVENTURE ON KAMI'S ISLAND- [OP15-EB04]
├── Starter Decks
│   ├── -Straw Hat Crew- [ST-01]
│   └── -Straw Hat Crew- [ST-02]
├── Ultra Decks
│   ├── -The Three Captains- [ST-10]
│   └── -The Three Brothers- [ST-13]
├── Extra Boosters
│   ├── -MEMORIAL COLLECTION- [EB-01]
│   └── -Anime 25th Collection- [EB-02]
├── Premium Boosters
│   └── -ONE PIECE CARD THE BEST- [PRB-01]
├── Promotion Cards
└── Other Products
```

**Categoría asignada a cada producto = `set_name` del propio registro**, sin merge ni redirección. Si una carta `EB01-009` está en PRB-02 con filename `EB01-009_p1.png`, la categoría es `PREMIUM BOOSTER -ONE PIECE CARD THE BEST vol.2- [PRB-02]`. La versión "plana" `EB01-009.png` que está en EB-01 va a la categoría EB-01. Cada uno es un producto distinto con SKU distinto y categoría distinta.

**Resolver `set_type` (segundo nivel)** desde `card.set_name` con esta lógica:

```js
function resolveSetType(setName) {
  const name = (setName || '').toUpperCase();
  if (name.includes('STARTER DECK EX')) return 'Starter Decks EX';
  if (name.includes('ULTRA DECK')) return 'Ultra Decks';
  if (name.includes('STARTER DECK')) return 'Starter Decks';
  if (name.includes('PREMIUM BOOSTER')) return 'Premium Boosters';
  if (name.includes('EXTRA BOOSTER')) return 'Extra Boosters';
  if (name.includes('BOOSTER PACK')) return 'Booster Packs';
  if (name.includes('PROMOTION')) return 'Promotion Cards';
  return 'Other Products';
}
```

### Meta fields a WooCommerce

| Meta key | Valor | Ejemplo |
|---|---|---|
| `_card_number` | `card.uuid` (es el card number) | `EB04-001` |
| `_set_code` | prefijo del card number | `EB04` |
| `_set_full_name` | `card.set_name` completo | `BOOSTER PACK -ADVENTURE ON KAMI'S ISLAND- [OP15-EB04]` |
| `_set_full_code` | código entre corchetes del `set_name` | `OP15-EB04` |
| `_collector_number` | número dentro del set (3 dígitos) | `001` |
| `_rarity_code` | código oficial Bandai | `L`, `C`, `UC`, `R`, `SR`, `SEC`, `TR`, `P`, `SP`, `UNK` |
| `_rarity` | descriptivo lowercase | `leader`, `common`, `uncommon`, `rare`, `super_rare`, `secret_rare`, `treasure_rare`, `promo`, `special`, `unknown` |
| `_is_alt_art` | `"yes"` / `"no"` | `"no"` |
| `_color` | color tal como viene del scraper (puede ser dual) | `Red`, `Red/Yellow` |
| `_card_type` | tipo de carta normalizado a UPPERCASE | `LEADER`, `CHARACTER`, `EVENT`, `STAGE` |
| `_image_filename` | filename limpio derivado de `card.image` | `EB04-001.png` |

**Eliminado del prompt anterior:** `_op_card_id` era redundante con `_card_number` (ambos serían `card.uuid`). No lo incluyas.

**Mapeo rarity (incluye `SP CARD` y `undefined`):**

```js
const RARITY_MAP = {
  L:        { code: 'L',   label: 'leader' },
  C:        { code: 'C',   label: 'common' },
  UC:       { code: 'UC',  label: 'uncommon' },
  R:        { code: 'R',   label: 'rare' },
  SR:       { code: 'SR',  label: 'super_rare' },
  SEC:      { code: 'SEC', label: 'secret_rare' },
  TR:       { code: 'TR',  label: 'treasure_rare' },
  P:        { code: 'P',   label: 'promo' },
  'SP CARD':{ code: 'SP',  label: 'special' },
};

function mapRarity(raw) {
  if (!raw) return { code: 'UNK', label: 'unknown' };
  return RARITY_MAP[raw] || { code: 'UNK', label: 'unknown' };
}
```

**Normalización de `card_type`:** siempre `String(card.card_type || 'UNKNOWN').toUpperCase()` antes de poblar el meta `_card_type`.

### Búsqueda en el sitio oficial (deep-link por `series_id`)

Tras sincronizar y, opcionalmente, durante la navegación normal del binder, el usuario debe poder abrir el listado oficial filtrado por la serie correspondiente.

**Fuente de verdad:** archivo `server/data/sets.json` con un array de sets:

```json
[
  {
    "series_id": "569115",
    "set_name": "BOOSTER PACK -ADVENTURE ON KAMI'S ISLAND- [OP15-EB04]",
    "set_full_code": "OP15-EB04",
    "set_type": "Booster Packs"
  }
]
```

- `series_id`: el `value` del `<option>` correspondiente en el dropdown del sitio oficial.
- `set_name`: el `label` del option, idéntico al que ya viene en cada carta de `db.json` (incluyendo el apóstrofe tipográfico `'`).
- `set_full_code`: extraído por regex del corchete final (`/\[([^\]]+)\]\s*$/`).
- `set_type`: resultado de `resolveSetType(set_name)`.

**Cómo se rellena:**

1. **Vía scraper extendido**: `officialScraper.js` ya lee `seriesOptions` al inicio del scrape. Antes de iterar las series, escribir `data/sets.json` con todos los sets (con su `series_id`), incluso aunque no se descarguen cartas nuevas. Una sola escritura adicional por scrape.
2. **Vía script aparte (`npm run sets`)**: nuevo script `server/src/utils/refreshSets.js` que abre solo la página de listado, lee el dropdown y escribe `data/sets.json` sin descargar ninguna carta. Útil cuando solo cambia el catálogo de sets sin que haya cartas nuevas.

Implementa **(1)** para que cualquier scrape mantenga el archivo al día, y además **(2)** como atajo rápido cuando solo quieras actualizar metadata de sets.

**URL final:** el cliente construye la URL con

```js
function buildOfficialSeriesUrl(seriesId) {
  return `https://en.onepiece-cardgame.com/cardlist/?series=${encodeURIComponent(seriesId)}`;
}
```

Y abre con `window.open(url, '_blank', 'noopener,noreferrer')`.

**Dónde se expone en la UI:**

- **En `FilterBar`**: cuando el usuario selecciona un `selectedSet` distinto de `ALL`, mostrar un botón pequeño "Ver en sitio oficial" al lado del `<select>`. Al click abre la URL con el `series_id` correspondiente. Si `series_id` no está en `sets.json` para ese set (BD desactualizada), deshabilitar el botón con tooltip explicativo.
- **En `SyncDialog` status `done`**: además del resumen `created/updated/skipped/failed`, calcular el conjunto único de `set_name`s presentes en los items sincronizados y listar para cada uno un link "Ver `OP15-EB04` en sitio oficial". Permite al usuario auditar el set recién publicado contra la fuente.
- **En `SelectionPanel`**: opcional — agrupar visualmente los items por set y mostrar el deep link junto al header del grupo. Si añade ruido, dejarlo solo para `FilterBar` y `SyncDialog`.

**Cómo se entera el cliente de los sets:** un solo `GET /api/sets` al montar `Home.jsx` (análogo a `useCards`), expuesto como un `Map<set_name, { series_id, set_full_code, set_type }>` vía un hook `useSets()`. `FilterBar` y `SyncDialog` consultan ese mapa para resolver el `series_id` localmente sin pedir nada extra al servidor. Si el mapa está vacío (BD recién clonada, sin `sets.json`), los botones quedan deshabilitados con tooltip *"Ejecuta `npm run sets` en el server para habilitar los enlaces al sitio oficial"*.

### Auth, batching, duplicados
- **Auth interna:** header `x-api-key` validado contra `INTERNAL_API_KEY` (replicar onplay-manager).
- **Sync por lotes de 50** con cache + Promise-dedupe de categorías.
- **SKU duplicado en WC:** comportamiento **upsert** — `PUT` actualizando solo `regular_price` y `stock_quantity`; si no existe → `POST` creando.

---

## Plan de implementación

### Fase 0 — Bootstrap (YA EJECUTADA en v3)

Inspección completada. Ver "Realidad de la BD" arriba. **Si vas a re-ejecutarla, confirma que el shape no cambió** (especialmente que sigan siendo los mismos 10 campos y que `image` siga prefijada con `/images/cards/`).

### Fase 1 — Server: endpoint de sync **(YA IMPLEMENTADA en commit `f91f78e`)**

Estructura existente:

```
server/
├── .env.example                    # ya tiene WOO_*, INTERNAL_API_KEY, PUBLIC_IMAGE_BASE
├── src/
│   ├── middleware/
│   │   └── auth.js                 # valida x-api-key contra INTERNAL_API_KEY ✓
│   ├── services/
│   │   ├── categoryService.js      # cache + Promise-dedupe, jerarquía 3 niveles ✓
│   │   ├── wooService.js           # wrapper @woocommerce/woocommerce-rest-api ✓
│   │   └── productMapper.js        # carta OP → payload WooCommerce ✓
│   ├── utils/
│   │   ├── cardId.js               # getFileName, getFileBase ✓
│   │   ├── skuBuilder.js           # buildSku(card) → string ✓
│   │   ├── setTypeResolver.js      # resolveSetType(setName) → string ✓
│   │   └── rarityMap.js            # RARITY_MAP + mapRarity helper ✓
│   └── controllers/
│       └── syncController.js       # POST /api/sync-batch ✓
```

### Fase 1.5 — Server: deep-link a sitio oficial (NUEVO en v4)

Crear/modificar:

```
server/
├── data/
│   └── sets.json                   # (NUEVO) generado por scraper o script
├── src/
│   ├── controllers/
│   │   └── setsController.js       # (NUEVO) GET /api/sets
│   ├── routes/
│   │   └── cardRoutes.js           # añadir GET /sets
│   ├── scrapers/
│   │   └── officialScraper.js      # (MODIFICAR) escribir sets.json al iniciar
│   └── utils/
│       └── refreshSets.js          # (NUEVO) script puntual para regenerar sets.json
├── package.json                    # (MODIFICAR) añadir script "sets"
```

**`officialScraper.js` (cambio mínimo):**

Después de obtener `seriesOptions` (línea ~46) y antes del `for (const series of seriesOptions)`, escribir `sets.json`:

```js
const setsManifest = seriesOptions.map(opt => ({
    series_id: opt.value,
    set_name: opt.label,
    set_full_code: (opt.label.match(/\[([^\]]+)\]\s*$/) || [])[1] || '',
    set_type: resolveSetType(opt.label),  // import desde utils/setTypeResolver
}));
await fs.outputJson(SETS_PATH, setsManifest);
console.log(`📚 Manifest de sets guardado: ${setsManifest.length} sets`);
```

donde `SETS_PATH = path.join(__dirname, '../../data/sets.json')`. Esto se ejecuta una sola vez por scrape, no impacta el flujo de descarga de cartas.

**`utils/refreshSets.js` (script independiente):**

```js
const puppeteer = require('puppeteer');
const fs = require('fs-extra');
const path = require('path');
const { resolveSetType } = require('./setTypeResolver');

const URL = 'https://en.onepiece-cardgame.com/cardlist/';
const SETS_PATH = path.join(__dirname, '../../data/sets.json');

(async () => {
    const browser = await puppeteer.launch({ headless: 'new', args: ['--no-sandbox'] });
    const page = await browser.newPage();
    page.setDefaultNavigationTimeout(0);
    await page.goto(URL, { waitUntil: 'domcontentloaded' });

    const options = await page.evaluate(() => {
        const sel = document.querySelector('select[name="series"]');
        if (!sel) return [];
        return Array.from(sel.options)
            .filter(o => o.value && o.value !== 'ALL')
            .map(o => ({ value: o.value, label: o.innerText.replace(/<[^>]*>/g, ' ').replace(/\s+/g, ' ').trim() }));
    });

    const manifest = options.map(opt => ({
        series_id: opt.value,
        set_name: opt.label,
        set_full_code: (opt.label.match(/\[([^\]]+)\]\s*$/) || [])[1] || '',
        set_type: resolveSetType(opt.label),
    }));

    await fs.outputJson(SETS_PATH, manifest);
    console.log(`✅ ${manifest.length} sets escritos en ${SETS_PATH}`);
    await browser.close();
})().catch(err => { console.error(err); process.exit(1); });
```

Añadir al `package.json` del server: `"sets": "node src/utils/refreshSets.js"`.

**Endpoint `GET /api/sets`:**

```js
// controllers/setsController.js
const fs = require('fs-extra');
const path = require('path');
const SETS_PATH = path.join(__dirname, '../../data/sets.json');

async function getAllSets(req, res) {
    try {
        if (!await fs.pathExists(SETS_PATH)) {
            return res.json([]);  // BD aún sin manifest; cliente debe degradar
        }
        const sets = await fs.readJson(SETS_PATH);
        res.json(sets);
    } catch (err) {
        res.status(500).json({ error: 'No se pudo leer sets.json', detail: err.message });
    }
}

module.exports = { getAllSets };
```

Registrar en `routes/cardRoutes.js`:

```js
router.get('/sets', setsController.getAllSets);
```

**Bootstrap inicial:** después de aplicar v4, correr `npm run sets` una vez para poblar `data/sets.json` sin tener que esperar al próximo scrape completo.

**Dependencias:** `@woocommerce/woocommerce-rest-api` y `dotenv` **ya están instalados** en `server/package.json`. No hay que añadir nada.

**`categoryService` — soporte jerárquico de 3 niveles:**

```js
async function obtenerIdCategoria({ root, type, set }) {
  const rootId = await getOrCreate(root, parent: 0);
  const typeId = await getOrCreate(type, parent: rootId);
  const setId  = await getOrCreate(set,  parent: typeId);
  return setId;
}
```

- Cache en memoria con key compuesta `{root}>{type}>{set}` para evitar lookups repetidos.
- Promise-dedupe: si dos items concurrentes piden la misma categoría, solo una promesa se ejecuta.
- Cache también de IDs intermedios (`root` y `type`) para que toda la sesión los reuse.

**Endpoint principal: `POST /api/sync-batch`**

Recibe (acepta tanto `fileName` como el `image` completo para flexibilidad):

```json
{
  "items": [
    { "fileName": "EB04-001.png", "quantity": 4, "price_clp": 1500 },
    { "image": "/images/cards/EB01-009_p1.png", "quantity": 2, "price_clp": 800 }
  ]
}
```

**Lógica por item:**

1. Resolver el filename buscado: `item.fileName || item.image?.split('/').pop()`. Si no hay nada → `skipped` con razón `"missing_identifier"`.
2. Buscar la carta en `db.json` por `getFileName(card) === fileName`. Si no existe → `skipped` con razón `"card_not_found"`.
3. Construir SKU con `buildSku(card)`. Si falla → `skipped` con razón `"invalid_card"`.
4. Resolver categoría jerárquica:
   - `root` = `"One Piece TCG"`
   - `type` = `resolveSetType(card.set_name)`
   - `set` = `card.set_name` (tal como viene del scraper, ej. `BOOSTER PACK -ADVENTURE ON KAMI'S ISLAND- [OP15-EB04]`)
5. Verificar si SKU ya existe en WC (`GET /products?sku=...`).
   - Si existe → `PUT` actualizando solo `regular_price` y `stock_quantity`. Marcar como `updated`.
   - Si no → `POST` con payload completo. Marcar como `created`.
6. Payload de creación (`POST`):
   - `name`: `{Card Name} - {uuid}` (ej. `Jewelry Bonney - EB04-001`). Para alt-arts añadir sufijo: `Jewelry Bonney - EB04-001 (Alt Art P1)`.
   - `sku`: el calculado
   - `regular_price`: `String(price_clp)` (WC requiere string)
   - `manage_stock: true`
   - `stock_quantity`: `quantity` recibido
   - `status: "publish"`
   - `images`: omitir si `PUBLIC_IMAGE_BASE` contiene `localhost`; si no, `[{ src: "${PUBLIC_IMAGE_BASE}${card.image}" }]` (nota: `card.image` ya empieza por `/images/cards/...`).
   - `categories`: `[{ id: <setId resuelto> }]`
   - `meta_data`: los 11 meta fields definidos arriba (mapeando rarity con `mapRarity`, normalizando `card_type` a UPPERCASE, derivando `_set_full_code` por regex sobre `set_name` que captura el contenido de los corchetes finales).
7. Capturar errores por item, **no abortar el batch**. Devolver:

```json
{
  "created": 12,
  "updated": 3,
  "skipped": [{ "fileName": "...", "reason": "..." }],
  "failed": [{ "fileName": "...", "error": "..." }]
}
```

**Notas operativas:**
- **CORS:** ya existe whitelist por `CORS_ORIGINS` (CSV) en `server/src/index.js`. **No introduzcas un `CLIENT_URL` aparte** — añade el origin del cliente a la lista existente.
- **No toques `nodemon.json`**: ya ignora `data/*` y `public/*` correctamente.
- **No toques el scraper.**
- **Reprints:** modelados como registros independientes de `db.json`. No hay merge — cada uno es un producto WC distinto. Esto está validado en Fase 0; si encuentras una contradicción durante la implementación, **detente y pregunta**.

### Fase 2 — Client: estado de selección y UI

Crear:

```
client/src/
├── hooks/
│   └── useSelection.js             # estado de cartas seleccionadas + qty + precio + localStorage
├── services/
│   └── syncService.js              # POST a /api/sync-batch en lotes de 50
├── utils/
│   └── cardId.js                   # getFileName, buildSku (port del server)
├── components/
│   ├── SelectableCard.jsx          # wrapper sobre CardItem con botón "Agregar" / checkmark
│   ├── SelectionPanel.jsx          # panel lateral (sidebar desktop, drawer mobile)
│   ├── SelectionItemRow.jsx        # fila editable: img mini, nombre, qty, precio CLP, eliminar
│   ├── BulkEditBar.jsx             # multiplicador de precios, qty masivo
│   └── SyncDialog.jsx              # confirmación + progreso de sync + resumen final
```

**Forma del estado** (Map para acceso O(1) por filename):

```js
// useSelection.js
const [selection, setSelection] = useState(new Map());
// key: getFileName(card) -> "EB04-001.png", "EB01-009_p1.png"
// value: { card, quantity: 1, price_clp: 0 }

const add = (card) => { /* upsert con qty=1, price_clp=0 */ };
const remove = (fileName) => { /* delete */ };
const update = (fileName, patch) => { /* merge */ };
const bulkUpdatePrices = (multiplier) => { /* aplicar a todos */ };
const bulkSetQuantity = (n) => { /* aplicar a todos */ };
const clear = () => { /* reset */ };
```

**Persistencia:** serializar `selection` a `localStorage` con key `binder-op-selection-v1`. Hidratar al montar. Guardar con debounce 300ms.

**Integración en la app:**

- **No tocar `App.jsx`** salvo si hace falta envolver en un Provider. La grilla y el panel se montan dentro de `client/src/pages/Home.jsx`, que es donde vive todo el layout.
- En `CardItem` (o su wrapper `SelectableCard`): botón `+` que llama a `add(card)`. Si ya está seleccionada, mostrar checkmark verde + click para remover.
- Mostrar **el SKU previsto** en el detalle de cada carta seleccionada usando la versión cliente de `buildSku`, así el usuario lo ve antes de sincronizar.
- `SelectionPanel`:
  - Desktop ≥ lg: sidebar fija a la derecha, ancho ~380px.
  - Mobile/tablet: drawer desde la derecha con FAB flotante mostrando el conteo.
  - Header: `N cartas seleccionadas — Total CLP: $XXX.XXX`
  - Lista scrolleable de `SelectionItemRow` (img 60×84 servida con `buildImageUrl(card.image)` desde `config.js`, nombre + uuid, SKU previsto en gris pequeño, inputs `qty` y `price_clp`, botón eliminar).
  - Footer:
    - `BulkEditBar` (multiplicador + qty masivo)
    - Botones: `Limpiar todo`, `Sincronizar a onplay.cl` (primario)
- Al hacer click en "Sincronizar":
  - **Validar** que todos los items tengan `price_clp > 0` y `quantity > 0`. Resaltar inválidos en rojo y bloquear sync.
  - Abrir `SyncDialog` con resumen previo y barra de progreso por lote.
  - `syncService.syncAll(items)` trocea en chunks de 50 y hace `POST /api/sync-batch` secuencialmente. Header `x-api-key: VITE_API_KEY`.
  - Resumen final: `X creados, Y actualizados, Z omitidos, W fallidos` con lista expandible de errores por item.
  - Después del sync exitoso, ofrecer botón `Limpiar selección`.

### Fase 3 — Bulk edit (P2)

En `BulkEditBar`:

- Input "Multiplicador" (default `1.0`, paso `0.1`) + botón "Aplicar a todos" → `bulkUpdatePrices(mult)`.
- Input "Cantidad por defecto" (default `1`) + botón "Aplicar a todos" → `bulkSetQuantity(n)`.
- Mostrar preview del impacto antes de aplicar.

### Fase 4 — Export CSV (P3)

Botón en footer del `SelectionPanel`: "Exportar CSV". Genera CSV con:

```
fileName, name, uuid, set_code, set_full_code, set_full_name, collector_number, rarity_code, rarity, is_alt_art, color, card_type, sku, quantity, price_clp, image_url
```

Usar `papaparse`. Trigger download via blob URL.

---

## Variables de entorno

**`server/.env`** (ya existe `.env.example` con `PORT` y `CORS_ORIGINS` — extenderlo):

```env
PORT=3001
CORS_ORIGINS=http://localhost:5173,http://localhost:5174

# WooCommerce
WOO_URL=https://onplay.cl
WOO_CK=ck_xxxxxxxxxxxxxxxx
WOO_CS=cs_xxxxxxxxxxxxxxxx

# Auth interna del endpoint /api/sync-batch
INTERNAL_API_KEY=<generar string aleatorio largo>

# Base pública para construir URLs de imágenes en los payloads de WC.
# Si contiene 'localhost', el campo images se omite (WC no podría descargarlas).
PUBLIC_IMAGE_BASE=http://localhost:3001
```

**`client/.env`** (ya existe `.env.example` con `VITE_API_URL` — extenderlo):

```env
VITE_API_URL=http://localhost:3001
VITE_API_KEY=<mismo valor que INTERNAL_API_KEY>
```

`server/.env.example` y `client/.env.example` deben quedar versionados con valores placeholder.

---

## Convenciones a respetar

- **No rompas el scraper actual.** No alteres la lógica de descarga, paginación ni persistencia de cartas en `server/src/scrapers/officialScraper.js`, `server/src/services/scrapeJob.js`, `server/src/utils/seed.js`, ni `server/src/utils/fixDb.js`. **Excepción acotada para v4:** se permite añadir en `officialScraper.js` la escritura de `sets.json` justo después de leer `seriesOptions` (antes del `for`), siempre que no modifique el flujo de descarga existente. Si prefieres dejar el scraper completamente intacto, mueve esa escritura a `utils/refreshSets.js` y documenta que `npm run sets` debe correrse manualmente tras cada scrape.
- **No rompas el flujo de refresh actual** (botón en Navbar, polling, banner). Solo añades funcionalidad nueva al lado.
- **Identidad por `getFileName(card)`**, no `uuid`. El uuid es informativo (card number) pero no único entre reprints.
- **Server CommonJS**, **client ESM**.
- **Tailwind only** en cliente.
- Lógica de negocio en español.
- **Sin tests** — el repo no tiene framework. No introduzcas uno aquí.

---

## Criterios de aceptación

1. `server/` y `client/` arrancan con sus comandos actuales (`npm run dev`) y todo lo que ya funcionaba sigue funcionando: filtro por set, paginación, botón "Actualizar catálogo", banner de scrape en curso, estados de error.
2. En la UI puedo navegar el binder, filtrar por set, agregar cartas al panel de selección con SKU previsto visible.
3. Puedo editar cantidad y precio CLP por carta.
4. Con credenciales válidas en `.env`, "Sincronizar" crea productos en WooCommerce con:
   - Categoría jerárquica de **3 niveles** correctamente resuelta a partir de `card.set_name`.
   - SKU `OP-{FILEBASE_NORMALIZADO}` con sufijo `-P{N}` para `_p` y `-R{N}` para `_r`.
   - Los 11 meta fields poblados.
   - `_rarity_code` con código oficial y `_rarity` con descriptivo lowercase. `SP CARD` se mapea a `SP`/`special`. Rarity ausente → `UNK`/`unknown`.
   - `_card_type` normalizado a UPPERCASE.
5. Si un SKU ya existe → upsert (actualiza precio y stock), no duplica.
6. Lotes >50 se procesan en múltiples requests con barra de progreso visible.
7. Errores por carta no abortan el lote.
8. La selección persiste en `localStorage` entre refreshes.
9. **Deep-link al sitio oficial (Fase 1.5):**
   - Existe `server/data/sets.json` con un array de objetos `{ series_id, set_name, set_full_code, set_type }`, uno por cada `<option>` del dropdown del sitio oficial.
   - `GET /api/sets` devuelve ese array (o `[]` si el archivo aún no existe, sin error 500).
   - `npm run sets` regenera `sets.json` sin tocar `db.json` ni descargar imágenes de cartas.
   - Tras un sync exitoso, `SyncDialog` (estado `done`) lista un link **"Ver `<set_full_code>` en sitio oficial"** por cada set único presente en los items sincronizados. Cada link abre `https://en.onepiece-cardgame.com/cardlist/?series=<series_id>` en pestaña nueva con `noopener,noreferrer`.
   - En `FilterBar`, cuando `selectedSet !== "ALL"`, aparece un botón **"Ver en sitio oficial"** al lado del `<select>` que abre la URL del set actual. Si no hay `series_id` para ese set en `sets.json`, el botón queda deshabilitado con tooltip explicativo.
   - El cliente carga `/api/sets` una sola vez al montar (no por cada render) y resuelve los `series_id` en memoria.
10. **Casos de prueba específicos que deben funcionar** (todos validados contra `db.json` real):
   - `EB04-001.png` (Jewelry Bonney) → SKU `OP-EB04-001`, categoría `One Piece TCG > Booster Packs > BOOSTER PACK -ADVENTURE ON KAMI'S ISLAND- [OP15-EB04]`, `_rarity=leader`, `_card_type=LEADER`, `_color=Red/Yellow`.
   - `EB01-009.png` (en EB-01) → SKU `OP-EB01-009`, categoría `... > Extra Boosters > EXTRA BOOSTER -MEMORIAL COLLECTION- [EB-01]`, `_is_alt_art=no`.
   - `EB01-009_p1.png` (en PRB-02) → SKU `OP-EB01-009-P1`, categoría `... > Premium Boosters > PREMIUM BOOSTER -ONE PIECE CARD THE BEST vol.2- [PRB-02]`, `_is_alt_art=yes`.
   - `EB01-009_r1.png` (en PRB-02) → SKU `OP-EB01-009-R1`, misma categoría, `_is_alt_art=yes`. **No colisiona con `_p1`**.
   - `P-044.png` (Sabo, promo) → SKU `OP-P-044`, `_rarity=promo`.
   - `PRB02-001_p1.png` → SKU `OP-PRB02-001-P1`, `_set_code=PRB02`.

---

## Pregunta abierta para resolver durante implementación

**Imágenes en producción:** durante desarrollo local, WooCommerce de onplay.cl no podrá descargar imágenes desde `http://localhost:3001`. Soluciones:

- **A)** En dev, omitir el campo `images` y subir manualmente después.
- **B)** Implementar paso previo que suba imágenes a Media Library de WordPress vía `POST /wp-json/wp/v2/media` y use el `source_url` resultante.

**Para el MVP, implementa la opción A** (omitir `images` si `PUBLIC_IMAGE_BASE` contiene `localhost`). Documenta en README cómo migrar a B en producción.

---

## Entregable

Un solo PR con:

- Cambios en `server/`: middleware, services, utils, controller, ruta, `.env.example` extendido.
  - **Nuevo en v4:** `data/sets.json` (generado, no commiteado si está en `.gitignore`), `controllers/setsController.js`, ruta `GET /api/sets`, `utils/refreshSets.js`, script `"sets"` en `package.json`, y la escritura puntual de `sets.json` desde `officialScraper.js` (o exclusivamente desde `refreshSets.js` si decides dejar el scraper intacto).
- Cambios en `client/`: hook, services, utils (`cardId.js`, `buildSku` cliente), componentes, integración en `Home.jsx`, `.env.example` extendido.
  - **Nuevo en v4:** hook `useSets()` que cachea el `Map<set_name, { series_id, ... }>`, helper `buildOfficialSeriesUrl(seriesId)`, botón "Ver en sitio oficial" en `FilterBar`, sección de links por set en `SyncDialog` (estado `done`).
- Actualización del `CLAUDE.md` raíz documentando los nuevos endpoints (`/api/sync-batch`, `/api/sets`), el flujo de sync, la convención de SKU basada en filename, la lógica de categorías y el deep-link al sitio oficial vía `series_id`.
- README breve en raíz con pasos para configurar `.env`, **correr `npm run sets` la primera vez para poblar `data/sets.json`**, y hacer el primer sync de prueba (5-10 cartas) verificando que aparezcan los enlaces al sitio oficial.
- Sin cambios destructivos en `db.json`, `public/images/`, ni en el scraper / job / seed / fixDb existentes (el scraper sólo puede ganar la escritura de `sets.json` al inicio, según excepción documentada en "Convenciones").

**Empieza por la Fase 1.5 directamente** si la Fase 1 ya está implementada (commits `f91f78e`, `a90d59b`). Si detectas que `db.json` cambió de shape (campos nuevos/renombrados), detente y reporta antes de continuar.
