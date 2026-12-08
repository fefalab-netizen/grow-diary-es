# Diario de Cultivo

Un diario de cultivo pensado para el teléfono. Abre [el sitio en vivo](https://fefalab-netizen.github.io/grow-diary-es/) en tu teléfono, o abre `index.html` en un navegador.

Todo lo que escribes se guarda solo en ese navegador de ese dispositivo. Aquí no se sube nada.

Esta es la versión en español de [Grow Log](https://fefalab-netizen.github.io/grow-diary/). Usa su propio almacenamiento (los datos de la versión en inglés no se tocan), pero puede importar los respaldos exportados por la versión en inglés.

## Referencia de problemas de plantas

La pantalla **Referencia** (Inicio → Referencia) describe plagas, enfermedades, problemas de nutrientes y estrés ambiental comunes: cómo se ven, qué los causa, cómo prevenirlos y cómo tratarlos empezando por lo más suave (condiciones de cultivo, luego manual/mecánico, luego biológico y al final un producto específico). Es una guía general, no asesoramiento profesional. Evita pulverizar las flores al final de la floración y sigue siempre la etiqueta del producto y las leyes locales.

El texto está en un solo bloque reemplazable dentro de `index.html`, entre `/*REF*/` y `/*ENDREF*/` (`var REF = [...]`), con los campos `k`, `cat`, `name`, `aka`, `look`, `cause`, `prevent`, `treat` (`[nivel, texto]`) y `src` (`[nombre, url]`, que se muestran como "Fuentes"). Se puede editar o reemplazar sin tocar el resto de la app. Los dibujos pixel art están en su propio bloque entre `/*SPRITES*/` y `/*ENDSPRITES*/`.

Fuentes usadas (cada ficha enlaza sus 1-3 fuentes): las Pest Notes de UC IPM (Universidad de California), la Royal Horticultural Society (RHS), el manual de manejo integrado de plagas para cannabis y la guía de enfermedades del cannabis del Gobierno de Columbia Británica, los servicios de extensión de Purdue, Virginia Tech, Oregon State, Utah State, UF/IFAS, Rutgers, NC State, Kentucky, Maryland, Iowa State, Michigan State y Ontario OMAFRA, un artículo de Applied Sciences (MDPI) sobre carencias de nutrientes en cannabis, y la guía de estrés por calor de Sensi Seeds.
