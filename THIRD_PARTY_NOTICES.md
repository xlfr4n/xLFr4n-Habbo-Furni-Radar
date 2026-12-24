# THIRD-PARTY NOTICES
## Inventario de componentes externos — xLFr4n / Habbo Furni Radar

**Fecha de revisión:** 24 de diciembre de 2026  
**Rama revisada:** `main`  
**Dependencias empaquetadas:** no se encontró manifiesto de dependencias Python/Node en la raíz. El código utiliza la biblioteca estándar de Python.

---

# ESPAÑOL

## 1. APIs, fuentes de datos y servicios

El código consulta o puede consultar las siguientes fuentes:

| Servicio / fuente | Uso observado | Titular y condiciones |
|---|---|---|
| Habbo Collectibles Shop API | Catálogo de artículos y códigos de producto | Habbo / proveedor de la API; sus términos y derechos se mantienen |
| Habbo Collectibles Prices API | Información de precios de productos | Habbo / proveedor de la API; sus términos y derechos se mantienen |
| Habbo furnidata XML | Metadatos de furnis | Habbo; contenido y marcas de sus titulares |
| `nft-tokens.habbo.com` | Artwork e imágenes de coleccionables | Titulares de Habbo y/o titulares de los recursos correspondientes |
| CoinGecko API | Referencias de conversión ETH/USD/EUR | CoinGecko; sujeto a sus términos y límites |
| Discord Webhooks | Entrega de notificaciones | Discord; sujeto a sus términos y políticas |

Los datos, nombres, marcas, artwork, imágenes, precios, coleccionables y metadatos devueltos por estas fuentes no se convierten en propiedad de xLFr4n por ser consultados, almacenados o presentados por el radar.

## 2. Código y dependencias

El script principal `radar.py` utiliza la biblioteca estándar de Python (por ejemplo, `urllib`, `json`, `xml.etree`, `hashlib`, `datetime` y `zoneinfo`). No se identificó un conjunto de dependencias de terceros declarado por un manifiesto de paquetes en la raíz.

## 3. Acciones de GitHub

Los workflows revisados utilizan:

| Acción | Referencia | Licencia upstream identificada |
|---|---|---|
| `actions/checkout` | `v7` y `v4` | MIT |
| `actions/setup-python` | `v7` y `v5` | MIT |

Las acciones mantienen sus propios avisos y licencias.

## 4. Marcas y recursos

Habbo, Habbo Collectibles, Discord y CoinGecko son marcas o servicios de sus respectivos titulares. La referencia a dichos nombres no implica afiliación, patrocinio ni colaboración oficial.

## 5. Mantenimiento

Si se incorpora una nueva API, SDK, biblioteca, fuente gráfica o workflow, añádelo a este inventario con su versión o endpoint y licencia/términos upstream. No publiques secretos, webhooks ni credenciales.

---

# ENGLISH

## 1. APIs, data sources and services

The code queries or may query the following sources:

| Service / source | Observed use | Rights holder and terms |
|---|---|---|
| Habbo Collectibles Shop API | Item catalogue and product codes | Habbo / API provider; its terms and rights remain applicable |
| Habbo Collectibles Prices API | Product price information | Habbo / API provider; its terms and rights remain applicable |
| Habbo furnidata XML | Furniture metadata | Habbo; content and marks remain with their owners |
| `nft-tokens.habbo.com` | Collectible artwork and images | Habbo and/or the relevant asset rights holders |
| CoinGecko API | ETH/USD/EUR conversion references | CoinGecko; subject to its terms and limits |
| Discord Webhooks | Notification delivery | Discord; subject to its terms and policies |

Data, names, trademarks, artwork, images, prices, collectibles and metadata returned by these sources do not become xLFr4n's property merely because the radar queries, stores or presents them.

## 2. Code and dependencies

The main `radar.py` script uses the Python standard library (for example, `urllib`, `json`, `xml.etree`, `hashlib`, `datetime` and `zoneinfo`). No third-party dependency set declared by a root package manifest was identified.

## 3. GitHub Actions

The reviewed workflows use:

| Action | Reference | Identified upstream license |
|---|---|---|
| `actions/checkout` | `v7` and `v4` | MIT |
| `actions/setup-python` | `v7` and `v5` | MIT |

Actions retain their own notices and licenses.

## 4. Trademarks and assets

Habbo, Habbo Collectibles, Discord and CoinGecko are trademarks or services of their respective owners. References to these names do not imply affiliation, sponsorship or official collaboration.

## 5. Maintenance

When a new API, SDK, library, graphical source or workflow is introduced, add it to this inventory with its version or endpoint and upstream license/terms. Do not publish secrets, webhooks or credentials.
