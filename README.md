## Micrófono de Oro - Eurovision
 
Página web informativa sobre el Festival de Eurovisión, desarrollada con HTML, CSS y JavaScript puro (vanilla). El sitio presenta la historia y funcionamiento del certamen, además de galerías multimedia con los ganadores históricos y las presentaciones más icónicas del concurso.
 
##  Descripción
 
El proyecto está compuesto por tres páginas principales conectadas mediante una barra de navegación común:
 
- **Inicio (`index.html`)**: presenta el origen de Eurovisión, cómo funciona el festival, el sistema de votación y sus reglas de participación.
- **Ganadores (`Ganadores.html`)**: galería con 13 canciones ganadoras de distintas ediciones (2006–2025), cada una con reseña y video incrustado.
- **Presentaciones (`Presentaciones.html`)**: galería con 38 presentaciones icónicas del festival, también con reseña y video por cada una.
##  Estructura del proyecto
 
```
├── index.html              # Página de inicio - historia y reglas de Eurovisión
├── Ganadores.html           # Galería de canciones ganadoras
├── Presentaciones.html      # Galería de presentaciones icónicas
├── styles/
│   ├── style1.css           # Estilos de la página de inicio
│   ├── ganador.css          # Estilos de la página de ganadores
│   └── presentacion.css     # Estilos de la página de presentaciones
├── scripts/
│   └── main.js               # Navegación entre páginas (Ganadores/Presentaciones)
├── images/                  # Logos, banners y miniaturas (poster) de cada video
└── Videos/                  # Videos de las presentaciones y canciones ganadoras
```
 
## Características
 
- Diseño totalmente responsive (adaptable a móvil, tablet y escritorio).
- Navegación entre páginas mediante enlaces y funciones JavaScript (`goToWinners()`, `goToPresentaciones()`).
- Reproductores de video HTML5 (`<video controls>`) con imagen de portada (`poster`) para cada canción.
- Contenido organizado por secciones temáticas con imágenes de apoyo.
- Favicon personalizado en todas las páginas.

## Requisitos
- Un navegador web (Chrome, Firefox, Edge, etc.)
- No requiere instalación de dependencias ni servidor backend

## Cómo ejecutar
**Opción 1 — abrir directo:**
Haz doble click en `index.html` y se abre en tu navegador.

**Opción 2 — con servidor local (recomendado para evitar problemas de rutas):**
Si usas VS Code, instala la extensión **Live Server**, click derecho sobre `index.html` → **Open with Live Server**.
 
##  Tecnologías utilizadas
 
- **HTML5** – estructura y contenido semántico.
- **CSS3** – estilos y diseño responsive.
- **JavaScript** – interactividad y navegación entre páginas.

##  Autor
 
Christian Geovanni Xicara Cifuentes
