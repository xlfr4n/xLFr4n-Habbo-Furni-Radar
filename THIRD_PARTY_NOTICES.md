# THIRD-PARTY NOTICES
## Inventario de componentes externos — xLFr4n / Habbo Furni Radar

**Fecha de revisión:** 26 de diciembre de 2026  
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

## 5. Corte de la licencia MIT anterior

Este repositorio llegó a publicarse bajo la licencia MIT. Ese otorgamiento **no se revoca** para la instantánea que ya se publicó con MIT, y tampoco se extiende a los commits posteriores.

La última revisión cuyo archivo `LICENSE` es la MIT License es `e3386f1c363b9028e30ebbbb10303a04dacc1716`, etiquetada `mit-final`. Ese archivo empieza por «MIT License» y «Copyright (c) 2026 xlfr4n». El commit siguiente, `5f76817b29499db0d64aa09b334902421c0964c6`, sustituyó ese texto por la reserva `LicenseRef-xLFr4n-Proprietary`. `main` usa esa reserva.

Quien reutilice código tiene que identificar el commit. El árbol de `mit-final` sigue bajo MIT, con las condiciones de esa licencia, incluidos el aviso de copyright y la ausencia de garantía. El árbol actual no concede una licencia general: hace falta autorización previa y por escrito, como dice `LICENSE`. La MIT de la instantánea antigua no relicencia componentes de terceros que ya tuvieran su propia licencia, y la reserva nueva tampoco los relicencia.

La etiqueta marca el corte. No borra forks, clones ni copias que ya circularan bajo MIT.

## 6. Mantenimiento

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

## 5. Cutoff of the former MIT license

This repository was published under the MIT License. That grant **is not revoked** for the snapshot that was already published under MIT, and it does not extend to later commits.

The last revision whose `LICENSE` file is the MIT License is `e3386f1c363b9028e30ebbbb10303a04dacc1716`, tagged `mit-final`. That file begins with "MIT License" and "Copyright (c) 2026 xlfr4n". The next commit, `5f76817b29499db0d64aa09b334902421c0964c6`, replaced that text with the `LicenseRef-xLFr4n-Proprietary` reservation. `main` uses that reservation.

Anyone reusing the code has to identify the commit. The `mit-final` tree remains under MIT, with that license's conditions, including the copyright notice and the disclaimer of warranty. The current tree grants no general license: prior written permission is required, as `LICENSE` says. The MIT grant on the old snapshot does not relicense third-party components that already had their own license, and the new reservation does not relicense them either.

The tag marks the cutoff. It does not delete forks, clones or copies that were already circulating under MIT.

## 6. Maintenance

When a new API, SDK, library, graphical source or workflow is introduced, add it to this inventory with its version or endpoint and upstream license/terms. Do not publish secrets, webhooks or credentials.
