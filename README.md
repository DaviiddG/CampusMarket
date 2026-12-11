# CampusMarket

Marketplace para la comunidad universitaria: los estudiantes emprendedores publican sus productos y los demás los descubren, preguntan por chat y hacen pedidos.

**[Ver la aplicación](https://campus-market-ten-xi.vercel.app)**

![Feed de productos](docs/screenshots/inicio.png)

| Chat en tiempo real | Perfil del emprendedor |
|---|---|
| ![Chat](docs/screenshots/chat.png) | ![Perfil](docs/screenshots/perfil.png) |

<p>
  <img src="docs/screenshots/inicio-movil.png" width="31%" alt="Feed en el celular">
  <img src="docs/screenshots/buscar.png" width="31%" alt="Búsqueda en el celular">
  <img src="docs/screenshots/publicar.png" width="31%" alt="Publicar un producto en el celular">
</p>

*Capturas con datos de ejemplo.*

## Funcionalidades

- **Publicaciones** con foto, precio y categoría; me gusta, comentarios y guardados.
- **Chat en tiempo real** entre comprador y vendedor.
- **Pedidos**: el comprador elige punto de encuentro y medio de pago; el vendedor actualiza el estado.
- **Reseñas** con calificación y foto.
- **Notificaciones** en vivo, seguidores y búsqueda de negocios.
- **Roles** de usuario, emprendedor y administrador, con panel de administración.
- **Recorrido guiado** para usuarios nuevos y diseño adaptado a celular y escritorio.

## Tecnologías

| Parte | Herramientas |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Motion, React Router |
| Backend | Supabase: PostgreSQL, Auth, Realtime y Storage |
| Seguridad | Row Level Security en la base de datos y cabeceras CSP |
| Despliegue | Vercel |

## Estructura

```
src/
├── pages/        pantallas (feed, perfil, chat, pedidos, administración…)
├── components/   componentes por área: chat, home, layout, ui
├── contexts/     estado global: sesión, feed, notificaciones y recorrido
├── hooks/        autenticación y chat en tiempo real
└── lib/          cliente de Supabase y utilidades
supabase/sql/     tablas y políticas de seguridad
```

## Cómo ejecutarlo

Necesitas Node.js 20 o superior y un proyecto de Supabase.

```bash
git clone https://github.com/DaviiddG/CampusMarket.git
cd CampusMarket
npm install
cp .env.example .env.local   # completa tus claves de Supabase
npm run dev
```

## Autor

Oscar David González Ibáñez · [@DaviiddG](https://github.com/DaviiddG)
