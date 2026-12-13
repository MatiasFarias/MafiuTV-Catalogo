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
**Catálogo versión 13** · 105 señales · 🟢 104 · 🟡 0 · 🔴 1 · ⚪ 0

Última verificación: 12-12-2026 21:20 (hora de Chile) desde Chile.

### Nacional

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 1 | Canal 13 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 2 | Mega | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 3 | Chilevisión | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 4 | TVN | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 5 | T13 En Vivo | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 6 | Meganoticias Ahora | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 7 | CHV Noticias | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 8 | 24 Play | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |

### Más Chile

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 10 | NTV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 11 | TV Senado | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 12 | La Red | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 13 | TV+ | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 14 | TVN 3 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 15 | TV Chile | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 16 | Bío Bío TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 17 | UChile TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 18 | Santiago TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 19 | UCV TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 40 | CDTV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 41 | Deportes13 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 42 | 13 Go 1 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 43 | 13 Go Humor | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 44 | 13 Go Viajes | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |

### Regionales

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 20 | Iquique TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 21 | Antofagasta TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 22 | Holvoet TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 23 | Thema TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 24 | TVR | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 25 | VTV Aconcagua | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 26 | Canal 2 San Antonio | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 27 | UTalca TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 28 | Contivisión | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 29 | Canal 9 Bío-Bío | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 30 | TVU | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 31 | TV UCT | 🔴 Caída | 12-12-2026 21:20 · Chile | lista 404:  Not found Not found |
| 32 | Teleangol | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 33 | Décima TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 34 | Canal 2 Quellón | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 35 | Santa María TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 36 | ITV Patagonia | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 37 | Pingüino TV | 🟢 Funciona | 12-12-2026 21:20 · Chile | intermitente |
| 50 | Puranoticia TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 51 | Sextavisión | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 52 | Concepción TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 53 | El 3 de Conce | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 54 | Osorno TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |

### Internacional

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 100 | DW Español | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 101 | France 24 Español | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 102 | Canal 24 Horas | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 103 | TVE Internacional | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 104 | TV Pública | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 105 | TN | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 106 | teleSUR | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 107 | Señal Colombia | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 108 | Canal Once | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 109 | Canal 22 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 110 | TV UNAM | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 111 | Ecuador TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 112 | Paraguay TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 113 | DW English | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 114 | France 24 English | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 115 | Al Jazeera English | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 116 | NHK World-Japan | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 117 | CBS News 24/7 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 118 | Sky News | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 119 | Bloomberg TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 120 | Arirang TV | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 121 | Canal IPe | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 122 | TV Perú | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 123 | Once 3 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 124 | Canal 26 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 125 | Canal Sur | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 126 | Televisión Canaria | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 127 | TRT World | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 128 | CNA | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |

### Radios

| N.º | Canal | Estado | Última verificación | Detalle |
|---:|---|---|---|---|
| 200 | Cooperativa | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 201 | Radio Bío-Bío | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 202 | ADN Radio | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 203 | Radio Agricultura | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 204 | Tele13 Radio | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 205 | Radio Pauta | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 206 | Radio Duna | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 207 | Radio Futuro | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 208 | Rock & Pop | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 209 | Radio Concierto | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 210 | Radio Pudahuel | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 211 | Radio Infinita | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 212 | Radio Carolina | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 213 | Radio Beethoven | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 214 | Radio U. de Chile | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 215 | Bío-Bío Concepción | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 216 | Radio Festival | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 217 | Radio Maray | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 218 | Radio Polar | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 219 | Radio Sol | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 220 | Radio Corazón | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 221 | FM Dos | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 222 | Radio Imagina | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 223 | Los 40 | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 224 | Radio Romántica | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 225 | Radio Universo | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 226 | Sonar FM | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 227 | Radioactiva | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 228 | Positiva FM | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
| 229 | Radio Candela | 🟢 Funciona | 12-12-2026 21:20 · Chile |  |
<!-- estado:fin -->
