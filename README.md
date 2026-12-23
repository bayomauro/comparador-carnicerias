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

## Estructura

```
.
├── index.html    # Toda la aplicación (HTML + Tailwind + JS)
├── favicon.svg
└── README.md
```

## Notas técnicas

- Tailwind CSS y Lucide se cargan desde CDN con **versiones fijas** para evitar rupturas por actualizaciones automáticas.
