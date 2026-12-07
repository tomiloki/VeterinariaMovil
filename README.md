# Mascota Feliz — Clínica y farmacia veterinaria

Aplicación full-stack de gestión veterinaria: reserva de citas, perfiles de mascotas, farmacia con carrito y pago con Webpay en ambiente de integración. Incluye autenticación por roles (cliente, veterinario y administrador).

**Demo:** [veterinaria-movil.vercel.app](https://veterinaria-movil.vercel.app)

> El backend corre en el plan gratuito de Render: si estuvo inactivo, la primera carga puede tardar alrededor de un minuto mientras el servidor despierta.

![Inicio de Mascota Feliz](docs/screenshots/home.jpg)

| Servicios | Farmacia |
| --- | --- |
| ![Servicios](docs/screenshots/servicios.jpg) | ![Farmacia](docs/screenshots/farmacia.jpg) |

## Usuarios de prueba

| Rol | Usuario | Contraseña |
| --- | --- | --- |
| Cliente | `cliente_demo` | `Demo1234` |
| Veterinario | `veterinario_demo` | `Demo1234` |
| Administrador | `admin_demo` | `Demo1234` |

Flujo sugerido: ingresa como cliente, reserva una cita en `/reservar`, paga con Webpay y luego revisa la farmacia, el carrito y el pago de una orden.

## Stack

- **Backend:** Django + Django REST Framework + SimpleJWT
- **Frontend:** React + Vite + React Router
- **Base de datos:** SQLite (desarrollo y demo)
- **Pagos:** Webpay (Transbank, ambiente de integración)
- **Deploy:** frontend en Vercel, backend en Render

## Estructura

- `backend/backend/`: configuración de Django (settings, urls, wsgi).
- `backend/mascota_feliz/`: dominio del negocio (modelos, serializers, vistas, rutas y tests).
- `frontend/src/`: interfaz React (rutas públicas y protegidas, páginas y componentes).
- La API se expone bajo el prefijo `/api/`.

## Seguridad

- Secretos en variables de entorno; `.env` y archivos locales fuera del repositorio.
- JWT con expiración configurable.
- Límite de requests (throttling) en autenticación y pagos.
- El pago se valida con Webpay antes de marcar la transacción como exitosa.
- CORS y CSRF configurados por entorno.

## Levantar en local

### Backend

```bash
cd backend
cp .env.example .env        # completar DJANGO_SECRET_KEY
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_demo_data
python manage.py runserver
```

Backend en `http://127.0.0.1:8000`. Para reiniciar el catálogo de demostración: `python manage.py seed_demo_data --reset`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend en `http://localhost:5173`. Debe tener `VITE_API_URL=http://127.0.0.1:8000/api` en `frontend/.env`.

## Pruebas

```bash
# Backend
cd backend
python manage.py test

# Frontend
cd frontend
npm run lint
npm run build
```

## Deploy

- **Frontend (Vercel):** proyecto en `frontend/`, preset Vite, variable `VITE_API_URL` apuntando al backend.
- **Backend (Render):** el repositorio incluye `render.yaml`, que crea el servicio, genera `DJANGO_SECRET_KEY` y ejecuta migraciones y datos de demostración al iniciar.
