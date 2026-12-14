# Sitio web vSApp Ltda.

Sitio web corporativo de **vSApp Ltda.**, consultora chilena especialista en soluciones SAP PM (Mantenimiento de Planta), SAP PP (Planificación de Producción) y aplicaciones móviles conectadas a SAP S/4HANA.

## Arquitectura

Se optó por un un sitio multipáginas; `index.html`, `conozcanos.html`, `aplicaciones-moviles.html`, `servicios.html`. Esto con la decisión de poder tener mayor escalabilidad en cuanto a la evolución de los servicios que ofrece la empresa.


## Estructura de carpetas

```
00 Página Web/
├── index.html                     # Página inicial de presentación de VSAPP
├── conozcamos.html                # Página que describe la experiencia y clientes con los que ha trabajado VSAPP
├── aplicaciones-movibles.html     # Página que describe los servicios de aplicaciones móviles 
├── servicios.html                 # Página que describe los tipos de servicios a nivel proyecto, mejoras, soporte, etc.
├── README.md                      # Este archivo
├── css/
│   └── styles.css                 # Estilos (variables CSS, layout, responsive, animaciones)
├── js/
│   └── main.js                    # Lógica: navbar, scroll, animaciones, formulario, etc.
│   └── vsapp-dc.js                # Interacciones de la web (menú desplegable, selector de módulos).
│   └── vsapp-hero.js              # Portada del Inicio: navbar flotante que toma fondo al bajar, y red de nodos animada.
│   └── vsapp-motion.js            # Animación de carga común de todas las páginas.
└── assets/
    └── img/             # Carpeta reservada para imágenes reales (logo, fotos, capturas de la app)
```

> Los mockups de la app móvil en la sección "Aplicaciones móviles" están construidos en **CSS puro** (sin imágenes) como placeholders elegantes. Se recomienda reemplazarlos por capturas reales de la app PM Mobile cuando estén disponibles — ver sección "Cómo reemplazar los mockups" más abajo.

## Paleta de colores

| Uso | Color | Hex |
|---|---|---|
| Azul marino (base, navbar, fondos oscuros) | ■ | `#0A1F3D` |
| Azul marino profundo (overlays, footer) | ■ | `#071527` |
| Gris grafito (texto secundario) | ■ | `#4A5568` |
| Blanco / gris muy claro (fondos alternos) | ■ | `#F7F8FA` / `#FFFFFF` |
| Cian tecnológico (acento, CTAs) | ■ | `#2BB6A3` |
| Cian oscuro (hover/estados activos) | ■ | `#1F8C7E` |

## Tipografía

- **Playfair Display** (serif) para titulares — transmite carácter editorial/consultoría.
- **Inter** (sans-serif) para cuerpo de texto y UI — alta legibilidad en pantalla.

Ambas se cargan vía Google Fonts en el `<head>` de `index.html`.

## Formulario de contacto

Se deja en stadnby parar evaluación futura, requiere diseño, desarrollo e implementación.


## Accesibilidad

- Navegación semántica (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`).
- Enlace de salto al contenido principal (`skip-link`) visible al usar teclado.
- Contraste de color verificado entre texto y fondos (paleta oscura + acento cian sobre blanco/gris claro).
- Formulario con `<label>` asociados, mensajes de error con `role="alert"` y estado de envío con `aria-live="polite"`.
- Soporte de `prefers-reduced-motion` para desactivar animaciones a usuarios que lo prefieran.

## Edición y mantenimiento

Todo el código está comentado por bloques (HTML, CSS y JS) para facilitar cambios futuros sin depender de quien construyó el sitio originalmente. Las variables CSS en `:root` (inicio de `css/styles.css`) centralizan la paleta, tipografía y espaciado — modificar un color ahí lo actualiza en todo el sitio.
