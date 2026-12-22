# Portafolio — Brian Zuleta Tobón

Sitio personal: <https://brianzuto.github.io>

Desarrollador de software fullstack. Seis años construyendo sistemas empresariales:
facturación electrónica, inventarios multi-bodega y plataformas SaaS multi-tenant.

## Stack del sitio

HTML, CSS y JavaScript escritos a mano, sin framework ni build. Un solo archivo
autocontenido: la foto va embebida como data URI.

- Animación: GSAP 3.13 (ScrollTrigger, SplitText) y Lenis para el scroll suave, por CDN
- Tipografía: Bricolage Grotesque · Geist · Geist Mono (Google Fonts)
- Preloader tipo log de arranque, tarjetas de proyecto que se apilan, banda de texto ligada al scroll,
  línea de trayectoria que se dibuja, contadores y botón magnético
- Sin JavaScript o con `prefers-reduced-motion` el contenido se ve completo y estático
- Accesibilidad: HTML semántico, foco visible, nav con la sección activa

Para editar: se cambia `_tpl.html` y se regenera `index.html` reemplazando `PHOTO` por el data URI de `brian.jpg`.

## Contacto

- LinkedIn: <https://www.linkedin.com/in/brianzuletadev>
- GitHub: <https://github.com/BrianZuto>
