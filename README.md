<p align="center"><img src="logos/mafiutv.png" alt="MafiuTV" width="320" /></p>

# MafiuTV · Catálogo de canales

Lista de canales que usa la app **MafiuTV** (TV abierta chilena, señales regionales, internacionales y radios para Android TV, celulares y tablets), con el estado de cada señal.

La app incluye una copia del catálogo y, al abrirse, revisa si aquí hay una versión más nueva. Así, cuando un canal cambia su señal, la corrección llega sin reinstalar la app.

## Contenido

| Archivo | Para qué sirve |
|---|---|
| `catalogo.json` | Canales, secciones y fuentes de cada señal. |
| `catalogo.json.sig` | Firma del catálogo. La app solo acepta un catálogo cuya firma corresponda a la clave del autor; si el archivo se modifica sin esa clave, la app lo ignora y sigue con el que tiene. |
| `logos/` | Logos de los canales (`<id>.png`) y el de MafiuTV (`mafiutv.png`). |
| `estado.json` | Último resultado conocido de cada fuente. |
| `.github/workflows/estado.yml` | Verificación diaria (y a pedido) desde GitHub Actions. Solo actualiza `estado.json` y este README; no puede cambiar el catálogo, porque no tiene la clave de firma. |

Las señales pertenecen a sus emisores. Este catálogo solo apunta a sus transmisiones públicas y gratuitas en vivo; no aloja ni retransmite contenido.

## Estado de los canales

GitHub Actions (servidores en EE. UU.) verifica todos los días cerca de las 09:00 de Chile con el workflow *Estado de los canales*, que también se puede ejecutar a pedido. La verificación desde Chile se hace a pedido. Muchas señales chilenas solo se pueden ver desde Chile, así que:

- Una verificación **desde Chile** actualiza todas las señales.
- Una verificación **desde GitHub Actions** solo actualiza las señales que pudo confirmar funcionando. Las demás conservan su último estado guardado, con la fecha y el lugar desde donde se verificaron.

Las correcciones de fuentes se publican como un catálogo nuevo firmado; no las hace el workflow.

🟢 Funciona · 🟡 Funciona con una fuente de respaldo · 🔴 Caída · ⚪ Sin verificar

<!-- estado:inicio -->
**Catálogo versión 22** · 127 señales · 🟢 113 · 🟡 0 · 🔴 0 · ⚪ 14

Última verificación: 27-12-2026 15:08 (hora de Chile) desde GitHub Actions (EE. UU.).

### Nacional

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 1 | Canal 13 | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 2 | Mega | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 3 | Chilevisión | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 4 | TVN | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 5 | T13 En Vivo | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 6 | Meganoticias Ahora | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 7 | CHV Noticias | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 8 | 24 Play | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |

### Más Chile

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 10 | NTV | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 11 | TV Senado | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 12 | La Red | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 13 | TV+ | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 14 | TVN 3 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 15 | TV Chile | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 16 | Bío Bío TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 17 | UChile TV | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 18 | Santiago TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 19 | UCV TV | ⚪ Funciona, sin confirmar desde 13-12-2026 | 13-12-2026 19:17 · Chile |  |
| 38 | Mega 2 | ⚪ Sin verificar | — |  |
| 39 | MegaTiempo | ⚪ Sin verificar | — |  |
| 40 | CDTV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 41 | Deportes13 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 42 | 13 Go 1 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 43 | 13 Go Humor | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 44 | 13 Go Viajes | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 45 | Teletrak | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 46 | UCV TV 2 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 47 | EPA TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 48 | La Comarca TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |

### Regionales

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 20 | Iquique TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 21 | Antofagasta TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 22 | Holvoet TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 23 | Thema TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 24 | TVR | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 25 | VTV Aconcagua | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 26 | Canal 2 San Antonio | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 27 | UTalca TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 28 | Contivisión | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 29 | Canal 9 Bío-Bío | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 30 | TVU | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 31 | TV UCT | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 32 | Teleangol | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 33 | Décima TV | ⚪ Funciona, sin confirmar desde 25-12-2026 | 25-12-2026 15:47 · GitHub Actions (EE. UU.) |  |
| 34 | Canal 2 Quellón | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 35 | Santa María TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 36 | ITV Patagonia | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 37 | Pingüino TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 50 | Puranoticia TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 51 | Sextavisión | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 52 | Concepción TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 53 | El 3 de Conce | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 54 | Osorno TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 55 | Atacama Noticias | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 56 | Mi Radio TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 57 | Verso TV | 🟢 Funciona | 26-12-2026 14:43 · GitHub Actions (EE. UU.) |  |
| 58 | Oli TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 59 | Pichilemu TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 60 | TVO San Vicente | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 61 | UTV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 62 | Canal 30 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 63 | San Nicolás TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 64 | Tvinet | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 65 | Calbuco Net | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 66 | Canal 11 Aysén | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 67 | SurTV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 68 | Uniregión | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 69 | ADA TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 70 | Caldera Visión | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |

### Internacional

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 100 | DW Español | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 101 | France 24 Español | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 102 | Canal 24 Horas | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 103 | TVE Internacional | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 104 | TV Pública | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 105 | TN | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 106 | teleSUR | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 107 | Señal Colombia | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 108 | Canal Once | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 109 | Canal 22 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 110 | TV UNAM | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 111 | Ecuador TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 112 | Paraguay TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 113 | DW English | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 114 | France 24 English | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 115 | Al Jazeera English | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 116 | NHK World-Japan | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 117 | CBS News 24/7 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 118 | Sky News | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 119 | Bloomberg TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 120 | Arirang TV | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 121 | Canal IPe | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 122 | TV Perú | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 123 | Once 3 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 124 | Canal 26 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 125 | Canal Sur | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 126 | Televisión Canaria | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 127 | TRT World | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 128 | CNA | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |

### Radios

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 200 | Cooperativa | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 201 | Radio Bío-Bío | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 202 | ADN Radio | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 203 | Radio Agricultura | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 204 | Tele13 Radio | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 205 | Radio Pauta | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 206 | Radio Duna | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 207 | Radio Futuro | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 208 | Rock & Pop | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 209 | Radio Concierto | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 210 | Radio Pudahuel | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 211 | Radio Infinita | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 212 | Radio Carolina | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 213 | Radio Beethoven | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 214 | Radio U. de Chile | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 215 | Bío-Bío Concepción | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 216 | Radio Festival | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 217 | Radio Maray | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 218 | Radio Polar | ⚪ Funciona, sin confirmar desde 17-12-2026 | 17-12-2026 14:57 · GitHub Actions (EE. UU.) |  |
| 219 | Radio Sol | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 220 | Radio Corazón | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 221 | FM Dos | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 222 | Radio Imagina | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 223 | Los 40 | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 224 | Radio Romántica | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 225 | Radio Universo | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 226 | Sonar FM | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 227 | Radioactiva | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 228 | Positiva FM | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
| 229 | Radio Candela | 🟢 Funciona | 27-12-2026 15:08 · GitHub Actions (EE. UU.) |  |
<!-- estado:fin -->
