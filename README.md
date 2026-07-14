# Proyecto Especie 

Sitio web estático desarrollado como proyecto escolar en el **Instituto Superior de Comercio de Coquimbo (INSUCO)**, dentro del módulo de Desarrollo de Aplicaciones Web.

La página presenta fichas informativas de distintas especies animales (peces y reptiles), organizadas en galerías con imágenes y descripciones breves de cada una.

> Este fue mi primer proyecto de programación. Lo mantengo en el repositorio tal como quedó, como registro de mis inicios en el desarrollo web.

##  Contenido del sitio

| Página | Descripción |
|---|---|
| `index.html` | Portada con banner deslizante y accesos a las secciones |
| `Peces.html` | Galería de especies de peces (Killifish, Betta, Ramirezi, etc.) |
| `Lagartijas.html` | Galería de reptiles (Lagartija esbelta, Lagarto Teyú, Dracaena, etc.) |
| `generic.html` / `elements.html` | Páginas de la plantilla base (no editadas) |

## 🛠️ Tecnologías

- **HTML5** — estructura de todas las páginas
- **CSS3 / Sass** — estilos (los `.scss` fuente están en `assets*/sass/`)
- **JavaScript + jQuery** — slider de la portada y lightbox de las galerías
- **Font Awesome** — iconografía

No requiere backend ni build: son archivos estáticos servidos directamente.

## Estructura

```
Proyecto-especie-/
├── index.html          # Portada
├── Peces.html          # Galería de peces
├── Lagartijas.html     # Galería de reptiles
├── generic.html
├── elements.html
├── assets/  images/    # Recursos de la portada (plantilla Hielo)
├── assets2/ images2/   # Recursos de Peces (plantilla Multiverse)
└── assets3/ images3/   # Recursos de Reptiles (plantilla Lens)
```

Cada sección usa una plantilla distinta, por eso los recursos están separados en `assets`, `assets2` y `assets3`.

##  Cómo ejecutarlo

Clonar y abrir `index.html` en el navegador:

```bash
git clone https://github.com/Brax05/Proyecto-especie-.git
cd Proyecto-especie-
```

O levantar un servidor local (recomendado, para que carguen bien todos los recursos):

```bash
python3 -m http.server 8000
# Luego abrir http://localhost:8000
```

##  Autores

- **Brandon Muñoz** — [@Brax05](https://github.com/Brax05)
- **Benjamín Cortés**

##  Créditos y licencia

El sitio se construyó sobre plantillas gratuitas de terceros:

- [Hielo](https://templated.co/hielo) — TEMPLATED · CC BY 3.0
- [Multiverse](https://html5up.net/multiverse) — HTML5 UP · CC BY 3.0
- [Lens](https://html5up.net/lens) — HTML5 UP · CC BY 3.0

El contenido propio (textos e imágenes de las especies) es de uso educativo.
