# NovelNeko

Aplicación de escritorio para Windows (con interfaz al estilo **HakuNeko**) diseñada para explorar, leer y extraer capítulos desde páginas de novelas web en **EPUB, PDF, TXT, HTML, Markdown (`.md`) y JSON**.

> Este repositorio es únicamente para la **distribución pública** del instalable compilado (`NovelNeko.exe`). El código fuente no está publicado.

## Descarga

Descarga la última versión desde la sección de **[Releases](https://github.com/KanameTsukiyomi/NovelNeko/releases/latest)**:

- **`NovelNeko.exe`** — Ejecutable único para Windows 10/11 (no requiere instalar Python).
- **`LEEME.txt`** — Guía rápida de uso.
- **`Tutorial_NovelNeko_ES.mp4`** — Vídeo tutorial paso a paso en español (`2:31`, narración y subtítulos).

## Vídeo tutorial (Español)

Puedes descargar el tutorial paso a paso directamente desde el Release:  
**[Descargar Tutorial_NovelNeko_ES.mp4](https://github.com/KanameTsukiyomi/NovelNeko/releases/download/v1.0.0/Tutorial_NovelNeko_ES.mp4)**

## Características principales

- **Interfaz clásica de 3 paneles estilo HakuNeko**: selector de conector (con filtros por idioma `ES`, `EN`, `ZH`, `JA`, `KO`, `Multi` y favoritos), buscador/URL de novela y lista de capítulos con checkboxes, filtros, selección de rangos (`1-50`) y marca de capítulos ya descargados.
- **53 conectores integrados + conectores CSS personalizados**:
  - Universal (auto-detector), WordPress / Blogs de Novelas, RoyalRoad, **Readhive (`readhive.org`)**, **Wuxiaworld.eu / Readnovel.eu**, **Scribble Hub**, Archive of Our Own (AO3), Project Gutenberg.
  - JP: **Syosetu (`ncode` + `novel18`)**, **Kakuyomu**, **AlphaPolis**, Pixiv Novel.
  - CN/TW: Bookkor/Bookor, CZBooks, WFXS (`wfxs.tw`), Xbanxia, Full Novel (`quanben-xiaoshuo.com`), Novel543, Hetushu/Hetubook, 52shuku, ZHYS, Potato Novel/SpudNovel, Biquge (`biquge.tw`), 8book, PO18, TRXS, PTWXZ, DDXS, Yawen, Mikoo, DXS, IXDZS, DRXSW, Shuhaige, ILWXS, Douban Read, Qidian, JJWXC, Fanqie Novel, UDN Reading, Shuqi.
  - KR: **Diritto (`diritto.co.kr`)**, **Postype (`*.postype.com`)**, **Joara**, **KakaoPage**, **Munpia**, **Novelpia**, **Ridibooks**, **Bomtoon**, **Romantique (`toto-romance.com`)**, **Naver Series**, **MrBlue**, BookToki.
  - Editor integrado para añadir tus propios conectores mediante selectores CSS.
- **Listas de capítulos multipágina**: detecta y recorre automáticamente índices paginados (`?page=2`, `?p=2`, `/page/2/`, `_2.html`, `下一页`, `다음`, `rel="next"`, etc.), además del botón **`+Pág`** para anexar páginas cargadas manualmente en sitios con paginación JS/AJAX.
- **Modo Cadena (`Cadena ⇢`)**: extrae capítulos siguiendo el botón “Siguiente capítulo” en sitios sin tabla de contenidos.
- **Navegador integrado con perfil persistente (Edge WebView2)**:
  - Permite abrir sitios que requieren JavaScript o verificación manual (**`JS` → `Escanear`**).
  - Mantiene sesiones iniciadas (cookies, `localStorage`, `IndexedDB`) entre reinicios en `%APPDATA%\NovelNeko\browser_profile` (o `data\browser_profile` en modo portable con `portable.flag`).
  - Guardado cifrado y autocompletado nativo de cuentas y contraseñas (DPAPI de Windows), menú contextual y atajos `Ctrl+C` / `Ctrl+V` / `F5`.
  - Gestión del perfil desde *Configuración* (activar/desactivar, abrir carpeta y cerrar sesiones borrando cookies).
- **Lector integrado**: temas *Oscuro*, *Sepia* y *Claro*, ajuste de tamaño de fuente y navegación `← Ant.` / `Sig. →`.
- **Exportación flexible**: EPUB 3 válido con índice TOC, **PDF** (portada, índice clicable y soporte CJK vía Edge/Chrome), TXT, HTML, Markdown (`.md`) y JSON (compilado en libro y/o capítulos individuales).
- **Importación local**: abre archivos `.html` guardados desde tu navegador.

## Requisitos

- Windows 10 u 11 (64-bit).
- Microsoft Edge WebView2 Runtime (ya incluido en Windows 10/11).

## Aviso

NovelNeko no incluye ni integra herramientas para evadir CAPTCHAs, verificaciones anti-bot o paywalls. En sitios que requieran inicio de sesión o verificación humana, puedes completarla directamente en la ventana visible del navegador integrado o importar el HTML guardado.
