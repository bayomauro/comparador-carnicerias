# 🥩 Comparador de Carnicerías

Dashboard web para comparar precios entre las carnicerías **25 de Mayo** y **Red Angus**. Muestra cortes por kilogramo, promociones/packs y un simulador de compra que calcula cuánto conviene comprar en cada local.

## Funcionalidades

- Comparativa mano a mano de cortes por kg.
- Sección separada de promociones, packs y cajas de más de 1 kg, con precio equivalente por kg.
- Búsqueda por corte o producto y filtros por categoría y por local más barato.
- Simulador de compra: agregá cortes y compará el total en cada carnicería contra la compra mixta optimizada.
- Lista de compra optimizada copiable para compartir por WhatsApp.
- Tema claro/oscuro persistente.
- Datos en vivo desde Supabase, con estado de error visible y botón de reintento si falla la conexión.

## Datos

La app consulta la tabla `public.precios_carnicerias` de Supabase vía REST y muestra siempre los registros de la fecha más reciente.

La URL y la `publishable key` están embebidas en `index.html` porque un sitio estático necesita acceso desde el cliente. **La seguridad depende de que RLS solo permita `SELECT`** sobre esa tabla; no habilites `INSERT`, `UPDATE` ni `DELETE` para la clave pública.

## Correr localmente

No necesita build. Alcanza con servir la carpeta:

```bash
python3 -m http.server 8000
```

Y abrir <http://localhost:8000>.

## Publicar en GitHub Pages

1. Subí el repo a GitHub.
2. Andá a **Settings → Pages**.
3. En *Build and deployment* elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. Guardá y esperá unos minutos: queda publicado en `https://<usuario>.github.io/<repo>/`.

## Estructura

```
.
├── index.html    # Toda la aplicación (HTML + Tailwind + JS)
├── favicon.svg
└── README.md
```

## Notas técnicas

- Tailwind CSS y Lucide se cargan desde CDN con **versiones fijas** para evitar rupturas por actualizaciones automáticas.
- Para un proyecto más grande conviene compilar Tailwind en un archivo CSS propio en lugar de usar el Play CDN.
- Los datos se escapan antes de insertarse en el DOM.
