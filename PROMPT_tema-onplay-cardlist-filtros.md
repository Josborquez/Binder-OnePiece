# Prompt: Filtros de catálogo One Piece TCG en `tema-onplay` (estilo sitio oficial Bandai)

> **Cómo usar este prompt:** pégalo en Claude Code desde la raíz del repo del **tema-onplay** (child theme de WooCommerce en onplay.cl). Antes de empezar, lee el `style.css` y el `functions.php` del tema para entender la convención de hooks y enqueues. Las decisiones de diseño están cerradas en este documento.
>
> **Versión v1** — replica los filtros del listado oficial de Bandai (`https://en.onepiece-cardgame.com/cardlist/?series=<id>`) sobre las páginas de archivo de WooCommerce: **Color**, **Card Type**, **Illustration Type** y **Block Icon**. Los productos ya vienen con los meta fields necesarios desde el binder OP (ver "Origen de los datos").

---

## Contexto

`tema-onplay` es el child theme de onplay.cl (WordPress + WooCommerce). Los productos de One Piece TCG se publican desde el repo hermano **Binder OP**, que sincroniza vía REST API con los siguientes meta fields ya garantizados por carta:

| Meta key | Valores observados | Uso en filtros |
|---|---|---|
| `_color` | `Red`, `Green`, `Blue`, `Purple`, `Black`, `Yellow`, o duales `Red/Yellow` | **Color** |
| `_card_type` | `LEADER`, `CHARACTER`, `EVENT`, `STAGE` | **Card Type** |
| `_is_alt_art` | `"yes"` / `"no"` (derivado de sufijos `_p[N]` / `_r[N]` del filename) | **Illustration Type** (Normal vs Alternate Art) |
| `_block_icon` | `"0"`, `"1"`, `"2"`, `"3"`, `"4"` (string) | **Block Icon** |
| `_card_number` | `EB04-001`, `OP15-001`, `P-044`, etc. | (búsqueda por nº, opcional) |
| `_set_full_code` | `OP15-EB04`, `OP-01`, `EB-01`, `PRB-02` | (filtro por set existente) |
| `_rarity_code` | `L`, `C`, `UC`, `R`, `SR`, `SEC`, `TR`, `P`, `SP` | (filtro por rareza, opcional) |

> **No introduzcas custom taxonomies para esto.** Los datos viven en `meta_data`. Los filtros van a operar contra `wp_postmeta` mediante `meta_query` en la consulta principal del archivo de WooCommerce.

---

## Objetivo

Reproducir, en las páginas de archivo de productos de One Piece TCG (categoría raíz `One Piece TCG` y sus subcategorías Booster Packs, Starter Decks, etc.), un panel de filtros equivalente al del sitio oficial:

```
[ Color ]            ☐ Red  ☐ Green  ☐ Blue  ☐ Purple  ☐ Black  ☐ Yellow
[ Card Type ]        ☐ LEADER  ☐ CHARACTER  ☐ EVENT  ☐ STAGE
[ Illustration ]     ☐ Normal  ☐ Alternate Art
[ Block Icon ]       ☐ 1  ☐ 2  ☐ 3  ☐ 4
```

Comportamiento:

1. **Multi-select por dimensión, AND entre dimensiones.** Marcar `Red` y `Green` muestra cartas que sean Red **OR** Green; marcar además `LEADER` muestra cartas que sean (Red OR Green) **AND** LEADER.
2. **Cartas duales (`Red/Yellow`) matchean ambos colores.** El meta `_color` se compara con `LIKE` por color (no `=`), porque el valor puede ser `"Red/Yellow"`.
3. **El estado de filtros vive en la URL** como query params (`?op_color=red,green&op_type=leader&op_alt=alt&op_block=2,4`). Esto permite compartir links, navegar con back/forward y que la primera carga ya venga filtrada.
4. **Sin recargar para cambiar filtros**: al marcar/desmarcar un checkbox se actualiza la URL via `history.pushState` y se vuelve a renderizar la grilla (AJAX, ver "Render"). La paginación de WooCommerce sigue funcionando con los filtros aplicados.
5. **Compatible con el filtro de set existente.** Si onplay ya filtra por categoría (`/categoria-producto/one-piece-tcg/booster-packs/op15-eb04/`), los filtros de este prompt actúan **dentro** de la consulta de esa categoría — no la reemplazan.

---

## Arquitectura

### 1. Servidor: hook a la query principal

Engancharse a `pre_get_posts` para inyectar `meta_query` cuando estamos en un archivo de productos de One Piece TCG y hay parámetros `op_*` en la URL.

```php
// inc/op-filters/query.php
add_action( 'pre_get_posts', 'op_apply_card_filters' );

function op_apply_card_filters( $query ) {
    if ( is_admin() || ! $query->is_main_query() ) return;
    if ( ! op_is_card_archive() ) return;

    $meta_query = (array) $query->get( 'meta_query' );

    // Color (LIKE para matchear duales como "Red/Yellow")
    $colors = op_get_filter_values( 'op_color' );
    if ( ! empty( $colors ) ) {
        $color_clauses = [ 'relation' => 'OR' ];
        foreach ( $colors as $c ) {
            $color_clauses[] = [
                'key'     => '_color',
                'value'   => $c,
                'compare' => 'LIKE',
            ];
        }
        $meta_query[] = $color_clauses;
    }

    // Card Type (igualdad estricta en UPPERCASE — ya viene normalizado)
    $types = op_get_filter_values( 'op_type' );
    if ( ! empty( $types ) ) {
        $meta_query[] = [
            'key'     => '_card_type',
            'value'   => array_map( 'strtoupper', $types ),
            'compare' => 'IN',
        ];
    }

    // Illustration Type: "normal" => _is_alt_art = no, "alt" => yes
    $alt = op_get_filter_values( 'op_alt' );
    if ( ! empty( $alt ) ) {
        $alt_values = array_intersect( $alt, [ 'normal', 'alt' ] );
        $alt_meta = [];
        if ( in_array( 'normal', $alt_values, true ) ) $alt_meta[] = 'no';
        if ( in_array( 'alt', $alt_values, true ) )    $alt_meta[] = 'yes';
        if ( ! empty( $alt_meta ) ) {
            $meta_query[] = [
                'key'     => '_is_alt_art',
                'value'   => $alt_meta,
                'compare' => 'IN',
            ];
        }
    }

    // Block Icon (strings "1".."4")
    $blocks = op_get_filter_values( 'op_block' );
    if ( ! empty( $blocks ) ) {
        $meta_query[] = [
            'key'     => '_block_icon',
            'value'   => $blocks,
            'compare' => 'IN',
        ];
    }

    if ( count( $meta_query ) > 0 ) {
        $meta_query['relation'] = 'AND';
        $query->set( 'meta_query', $meta_query );
    }
}

function op_get_filter_values( $param ) {
    $raw = isset( $_GET[ $param ] ) ? sanitize_text_field( wp_unslash( $_GET[ $param ] ) ) : '';
    if ( $raw === '' ) return [];
    $values = array_filter( array_map( 'trim', explode( ',', $raw ) ) );
    return array_values( array_unique( $values ) );
}

function op_is_card_archive() {
    if ( ! function_exists( 'is_product_taxonomy' ) ) return false;
    if ( is_product_taxonomy() ) {
        $term = get_queried_object();
        if ( ! $term ) return false;
        return op_term_descends_from_root( $term, 'one-piece-tcg' );
    }
    if ( is_shop() ) {
        return ! empty( $_GET['op_color'] ) || ! empty( $_GET['op_type'] )
            || ! empty( $_GET['op_alt'] )   || ! empty( $_GET['op_block'] );
    }
    return false;
}

function op_term_descends_from_root( $term, $root_slug ) {
    if ( $term->slug === $root_slug ) return true;
    $ancestors = get_ancestors( $term->term_id, $term->taxonomy );
    foreach ( $ancestors as $aid ) {
        $a = get_term( $aid, $term->taxonomy );
        if ( $a && $a->slug === $root_slug ) return true;
    }
    return false;
}
```

### 2. Cliente: panel de filtros + render AJAX

**Markup del panel** (parcial PHP `inc/op-filters/template-panel.php`):

- Render arriba del loop de productos (hookear en `woocommerce_before_shop_loop` o equivalente del tema).
- Cuatro grupos de checkboxes con labels accesibles (cada `<label>` envuelve su `<input type="checkbox">`).
- Cada checkbox lleva `data-dim="color|type|alt|block"` y `data-value="red|...|leader|...|normal|alt|1..4"`.
- Estado inicial leído de la query string (server-render para que sea SEO-friendly y no haya flash al cargar).
- Botón **"Limpiar filtros"** visible solo si hay alguno activo.
- Contador "Mostrando X de Y" sobre el grid (Y = total sin filtros, X = con filtros). Traer Y con un segundo `WP_Query` cacheado por categoría (transient 5 min).

**JS** (`assets/js/op-filters.js`):

```js
(() => {
    const panel = document.querySelector('[data-op-filters]');
    if (!panel) return;

    const grid = document.querySelector('.products, ul.products, [data-op-grid]');
    const PARAM_BY_DIM = { color: 'op_color', type: 'op_type', alt: 'op_alt', block: 'op_block' };

    function readState() {
        const url = new URL(window.location.href);
        const state = {};
        for (const [dim, param] of Object.entries(PARAM_BY_DIM)) {
            const raw = url.searchParams.get(param) || '';
            state[dim] = raw ? raw.split(',').filter(Boolean) : [];
        }
        return state;
    }

    function writeState(state) {
        const url = new URL(window.location.href);
        for (const [dim, param] of Object.entries(PARAM_BY_DIM)) {
            const arr = state[dim] || [];
            if (arr.length) url.searchParams.set(param, arr.join(','));
            else url.searchParams.delete(param);
        }
        url.searchParams.delete('paged'); // reset paginación al cambiar filtros
        window.history.pushState(null, '', url.toString());
    }

    async function refreshGrid() {
        const url = new URL(window.location.href);
        url.searchParams.set('op_partial', '1');
        const html = await fetch(url.toString(), { credentials: 'same-origin' }).then(r => r.text());
        const dom = new DOMParser().parseFromString(html, 'text/html');
        const next = dom.querySelector('[data-op-grid-wrap]');
        const current = document.querySelector('[data-op-grid-wrap]');
        if (next && current) current.replaceWith(next);
    }

    panel.addEventListener('change', (e) => {
        const cb = e.target.closest('input[type="checkbox"][data-dim]');
        if (!cb) return;
        const state = readState();
        const dim = cb.dataset.dim, val = cb.dataset.value;
        const set = new Set(state[dim] || []);
        cb.checked ? set.add(val) : set.delete(val);
        state[dim] = [...set];
        writeState(state);
        refreshGrid();
    });

    panel.querySelector('[data-op-clear]')?.addEventListener('click', () => {
        for (const param of Object.values(PARAM_BY_DIM)) {
            const u = new URL(window.location.href);
            u.searchParams.delete(param);
            window.history.replaceState(null, '', u.toString());
        }
        refreshGrid();
        panel.querySelectorAll('input[type="checkbox"][data-dim]').forEach(cb => cb.checked = false);
    });

    window.addEventListener('popstate', refreshGrid);
})();
```

**Render parcial server-side**: cuando la URL trae `?op_partial=1`, el tema debe responder solo con `<div data-op-grid-wrap>…grid + paginación…</div>` (sin header/footer). Implementar con un hook `template_redirect` que detecte el flag y llame a las plantillas mínimas necesarias.

### 3. Encolado de assets

`functions.php` del tema (o archivo dedicado en `inc/op-filters/enqueue.php`):

```php
add_action( 'wp_enqueue_scripts', function () {
    if ( ! op_is_card_archive() ) return;
    $base = get_stylesheet_directory_uri();
    $ver  = wp_get_theme()->get( 'Version' );
    wp_enqueue_style(  'op-filters', "$base/assets/css/op-filters.css", [], $ver );
    wp_enqueue_script( 'op-filters', "$base/assets/js/op-filters.js",  [], $ver, true );
}, 20 );
```

---

## Estructura de archivos en el tema

```
tema-onplay/
├── inc/
│   └── op-filters/
│       ├── bootstrap.php          # require_once de los demás archivos, expone op_filters_init()
│       ├── query.php              # pre_get_posts + helpers (op_apply_card_filters, op_is_card_archive, ...)
│       ├── template-panel.php     # markup del panel (renderizado en woocommerce_before_shop_loop)
│       ├── partial.php            # respuesta cuando ?op_partial=1
│       └── enqueue.php            # wp_enqueue_scripts condicional
├── assets/
│   ├── css/op-filters.css
│   └── js/op-filters.js
└── functions.php                  # require_once 'inc/op-filters/bootstrap.php';
```

`functions.php` solo debe ganar **una línea**: `require_once get_stylesheet_directory() . '/inc/op-filters/bootstrap.php';`. Toda la lógica vive en `inc/op-filters/`.

---

## Diseño visual

- **Tipografía y colores** del tema padre — no introducir paleta nueva.
- Los checkboxes deben ser **píldoras tap-target ≥ 36px** en mobile.
- Color: usar un punto/swatch del color real al lado del label (`Red` → punto rojo, `Yellow` → punto amarillo, etc.).
- Block Icon: número grande (`1`, `2`, `3`, `4`) en píldora cuadrada.
- Illustration Type: dos labels — `Normal` y `Alternate Art`.
- **Sticky en desktop**: el panel queda fijo en el lado izquierdo del grid (≥ lg). En mobile, colapsable bajo un botón "Filtros" con conteo (`Filtros (3)`).

---

## Performance

1. **Index en `wp_postmeta`** para los 4 meta keys filtrables. Crear migración SQL o snippet WP-CLI:
   ```sql
   CREATE INDEX op_meta_color   ON wp_postmeta (meta_key(20), meta_value(50)) WHERE meta_key = '_color';
   CREATE INDEX op_meta_type    ON wp_postmeta (meta_key(20), meta_value(20)) WHERE meta_key = '_card_type';
   CREATE INDEX op_meta_alt     ON wp_postmeta (meta_key(20), meta_value(5))  WHERE meta_key = '_is_alt_art';
   CREATE INDEX op_meta_block   ON wp_postmeta (meta_key(20), meta_value(5))  WHERE meta_key = '_block_icon';
   ```
   (En MySQL 5.7 sin partial indexes, omitir el `WHERE` y aceptar el costo extra; o compilar con MariaDB que sí los soporta.)
2. **Cachear el conteo total por categoría** (sin filtros) en transient `op_count_<term_id>` con TTL 5 min para alimentar el "Y" del contador.
3. **Evitar `meta_query` con `LIKE` sobre `_color` cuando no hace falta**: si el usuario marca un único color y no hay duales en esa categoría, queda un `LIKE` igual; aceptable. La alternativa (taxonomía) la descartamos por simplicidad — los productos los publica el binder OP automáticamente y agregar un `wp_set_object_terms` por color requeriría tocar el sync.
4. **No usar `posts_per_page = -1`** en ningún query del panel; si necesitas listar valores únicos de un meta para construir checkboxes dinámicos, usa una query SQL directa con `DISTINCT meta_value` y cachea en transient.

---

## Compatibilidad

- **No romper otros archivos de tienda** (Magic, etc.). Toda la lógica se activa solo si `op_is_card_archive()` retorna true.
- **Respetar el orden y la paginación de WooCommerce** — `pre_get_posts` solo añade `meta_query`, no toca `orderby` ni `posts_per_page`.
- **No interferir con plugins de filtros existentes** (e.g., YITH WooCommerce Ajax Product Filter). Si hay uno activo y duplica funcionalidad, documentar en el README qué deshabilitar.
- **Probar con caché de página activa** (WP Rocket / LiteSpeed): la URL con query params debe quedar excluida de cache HTML, o configurar la regla "Cache Query Strings" para los 4 params `op_*`.

---

## Criterios de aceptación

1. Visito `/categoria-producto/one-piece-tcg/booster-packs/<set>/?op_color=red,green&op_type=leader` y veo solo cartas Leader que sean Red **o** Green (incluye duales `Red/Yellow`).
2. Marcar/desmarcar checkboxes actualiza la URL sin recargar y refresca la grilla en <500 ms para una categoría de ~200 productos.
3. La paginación funciona: en página 2 con filtros, los filtros se preservan y al cambiar uno se vuelve a página 1.
4. El conteo "Mostrando X de Y" refleja correctamente el resultado.
5. Compartir la URL (en otro navegador) muestra exactamente la misma selección de filtros marcados de inicio.
6. Botón "Limpiar filtros" deja la URL sin params `op_*` y muestra el catálogo completo.
7. En mobile, el panel colapsa bajo un botón "Filtros (N)" donde N es la cantidad de checkboxes activos.
8. **Casos específicos** que deben funcionar:
   - `?op_color=red` → incluye `Jewelry Bonney (EB04-001)` cuyo `_color = "Red/Yellow"`.
   - `?op_alt=alt` → incluye solo cartas con `_is_alt_art = "yes"` (filenames `_p[N]` o `_r[N]`).
   - `?op_block=2,4` → incluye cartas con `_block_icon` exactamente `"2"` o `"4"` (string).
   - `?op_type=character&op_color=blue` → solo personajes azules.
9. Lighthouse Mobile: el panel no debe degradar el LCP de la categoría más de 100 ms vs sin filtros.

---

## Fuera de alcance (para otra iteración)

- Filtros adicionales: rareza (`_rarity_code`), rango de poder (`_power`), counter, set específico (ya cubierto por la jerarquía de categorías).
- Búsqueda por nombre/número dentro del panel — onplay ya tiene buscador propio.
- Conteos por opción (`Red (42)`, `Green (18)`) — agradable pero costoso; postergar hasta tener metricas reales de carga.
- Persistir la última selección de filtros del usuario en cookie/localStorage.

---

## Entregable

Un solo PR sobre `tema-onplay` con:

- `inc/op-filters/` con los 5 archivos descritos.
- `assets/css/op-filters.css` y `assets/js/op-filters.js`.
- Línea `require_once` en `functions.php`.
- README breve en `inc/op-filters/README.md` documentando los 4 query params, los meta fields que consume, cómo deshabilitar el módulo (comentando el `require_once`), y los índices SQL recomendados.
- Sin tocar `style.css` global, ni los templates de `single-product.php`, ni los hooks de checkout.

**Origen de los datos**: los meta fields `_color`, `_card_type`, `_is_alt_art`, `_block_icon` son poblados por el repo Binder OP en cada sync (`POST /api/sync-batch`). Si alguno aparece vacío en producción, el problema está en el binder, no en el tema. No introducir defaults que oculten el bug.
