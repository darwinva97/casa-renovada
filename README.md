# H11 Arquitectura

Landing estática de una empresa de remodelación y arquitectura residencial con financiamiento en cuotas. Construida con [Astro](https://astro.build/) y desplegada en Cloudflare Pages.

## Stack

- **Astro 5** — sitio 100% estático.
- **CSS puro** — paleta cálida crema/terracota, tipografías DM Serif Display + Plus Jakarta Sans.
- **Botón flotante de WhatsApp** con animación de pulso.

## Características

- Hero con tarjetas flotantes y badge animado de "24 meses".
- 6 servicios (cocinas, baños, salas, ampliaciones, arquitectura, pintura).
- 3 planes de pago a crédito (3 / 12 / 24 meses).
- Sección de proceso en 4 pasos.
- Testimonios de clientes.
- FAQ desplegable.
- CTA final con botón a WhatsApp.

## Desarrollo

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # output en ./dist
npm run preview
```

## Despliegue

```bash
npx wrangler pages deploy dist --project-name=casa-renovada
```

## Personalización rápida

- **Número de WhatsApp**: variable `phone` en `src/components/WhatsAppButton.astro` y los enlaces directos en `src/pages/index.astro`.
- **Servicios, planes, testimonios y FAQ**: arrays al inicio de `src/pages/index.astro`.
- **Colores**: variables CSS en `src/layouts/Layout.astro`.

---

Hecho con Astro · Hogares renovados a tu ritmo.
