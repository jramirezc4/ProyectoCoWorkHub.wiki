# Entrega 2: migraci&#243;n a microservicios, integraci&#243;n y resiliencia

## 1. Objetivo

Esta entrega evoluciona el monolito Django de la primera entrega hacia una
arquitectura h&#237;brida. Se extrae el c&#225;lculo de cotizaciones a Flask, se
centraliza el tr&#225;fico con Nginx, se agrega procesamiento as&#237;ncrono con
Redis/Celery y se incorpora una integraci&#243;n externa mediante el patr&#243;n
Adapter.

La implementaci&#243;n local est&#225; lista para demostraci&#243;n con Docker Compose. El
despliegue en AWS Academy debe ejecutarse posteriormente en una instancia EC2.

## 2. Arquitectura implementada

```mermaid
flowchart LR
    Browser[Cliente web] --> Nginx[Nginx API Gateway]
    Nginx --> Django[Django: usuarios, reservas y pagos]
    Nginx --> Flask[Flask: cotizaciones]
    Django --> Flask
    Django --> PostgreSQL[(PostgreSQL)]
    Django --> Redis[(Redis Broker)]
    Redis --> Celery[Celery Worker]
    Django --> Weather[API de clima mediante Adapter]
```

### Servicios Docker Compose

| Servicio | Responsabilidad | Puerto |
|---|---|---|
| `django_web` | Aplicaci&#243;n principal, autenticaci&#243;n, reservas, suscripciones, pagos simulados, rese&#241;as y administraci&#243;n | `8000` interno |
| `flask_cost_service` | Microservicio extra&#237;do para c&#225;lculo de cotizaciones y endpoint JSON aliado de demostraci&#243;n | `5000` interno |
| `nginx` | API Gateway y proxy inverso para el cliente | `80` |
| `db` | Persistencia PostgreSQL | `5432` interno |
| `redis` | Message Broker y backend de resultados | `6379` interno |
| `celery_worker` | Procesamiento de tareas en segundo plano | interno |

El archivo [docker-compose.yml](../docker-compose.yml) usa health checks para
esperar a PostgreSQL, Redis y Flask antes de iniciar los servicios que
dependen de ellos.

## 3. Patr&#243;n Strangler

La funcionalidad de cotizaci&#243;n fue aislada progresivamente del monolito:

1. Django conserva el flujo de reserva y sus reglas de negocio.
2. Flask calcula el costo mediante `POST /api/v2/cotizaciones/`.
3. Django consume Flask a trav&#233;s de HTTP.
4. Nginx enruta el tr&#225;fico del microservicio sin exponer detalles internos.

El microservicio Flask est&#225; implementado en
[cost_service/app.py](../cost_service/app.py). Esta separaci&#243;n permite
reemplazar o escalar el c&#225;lculo sin modificar la aplicaci&#243;n completa.

## 4. Servicios e integraci&#243;n

### Servicio a proveer

Flask expone respuestas JSON para:

- `GET /health/`
- `POST /api/v2/cotizaciones/`
- `GET /api/v2/servicio-aliado/`

El &#250;ltimo endpoint es una simulaci&#243;n local del formato que entregar&#237;a el
equipo aliado. La integraci&#243;n real queda pendiente hasta recibir su URL y
contrato JSON.

### Servicio a consumir

La pantalla `/espacios/` consulta informaci&#243;n de sedes y espacios desde
Django y muestra disponibilidad, hora local y clima. El consumo HTTP del
servicio aliado simulado se conserva en
[integraciones/ally_client.py](../integraciones/ally_client.py) para la
demostraci&#243;n del contrato.

### API de terceros y Adapter

[integraciones/adapters.py](../integraciones/adapters.py) define la
abstracci&#243;n `WeatherProvider` y sus implementaciones:

- `WttrWeatherAdapter`: consulta real a `wttr.in`, sin API key.
- `HttpWeatherAdapter`: proveedor configurable mediante variable de entorno.
- `DemoWeatherAdapter`: solo para pruebas expl&#237;citas.

Para Medell&#237;n se consultan coordenadas exactas (`6.2442,-75.5812`) y se
muestra el clima real en `/espacios/`. Si el proveedor no responde, la
interfaz informa que el clima no est&#225; disponible.

## 5. Comunicaci&#243;n as&#237;ncrona

Al confirmar una reserva, Django env&#237;a la tarea
`send_reservation_confirmation` al broker Redis. Celery procesa la tarea y
crea una notificaci&#243;n persistida para el usuario.

Componentes relacionados:

- [coworkhub/celery.py](../coworkhub/celery.py)
- [core/tasks.py](../core/tasks.py)
- [core/models.py](../core/models.py)

La tarea puede observarse en los logs:

```powershell
docker compose logs -f celery_worker
```

## 6. Interfaz, usabilidad e internacionalizaci&#243;n

Se revisaron los flujos de registro, inicio de sesi&#243;n, reservas, pagos,
suscripciones, cancelaciones, rese&#241;as y administraci&#243;n. La auditor&#237;a est&#225;
documentada en [Auditoria-UX-UI.md](Auditoria-UX-UI).

La interfaz incluye:

- formularios con etiquetas, ayudas y mensajes de error;
- navegaci&#243;n responsive;
- selector de idioma espa&#241;ol/ingl&#233;s;
- reservas en intervalos de una hora y formato de 24 horas;
- disponibilidad de espacios por sede;
- tarjetas de pago y factura simuladas.

Las traducciones se gestionan con gettext en
[locale/es/LC_MESSAGES/django.po](../locale/es/LC_MESSAGES/django.po) y
[locale/en/LC_MESSAGES/django.po](../locale/en/LC_MESSAGES/django.po).

## 7. Ejecuci&#243;n local

### Requisitos

- Docker Desktop con Compose.
- Git.

### Arranque

```powershell
docker compose up --build -d
docker compose ps
```

La aplicaci&#243;n queda disponible en `http://localhost/`.

Rutas &#250;tiles:

| Ruta | Funci&#243;n |
|---|---|
| `/` | P&#225;gina principal |
| `/espacios/` | Sedes, salas, disponibilidad, hora y clima |
| `/reservas/crear/` | Crear reserva por horas completas |
| `/pagos/suscripciones/` | Planes y suscripciones simuladas |
| `/admin/` | Administraci&#243;n de usuarios, sedes, espacios, reservas y finanzas |

Cuenta administrativa local:

- Correo: `admin@demo.com`
- Contrase&#241;a: `password123`

Tarjeta de demostraci&#243;n:

- N&#250;mero: `4242 4242 4242 4242`
- Vencimiento: `12/30`
- CVV: `123`

### Validaci&#243;n

```powershell
docker compose exec django_web python manage.py check
docker compose exec django_web python manage.py test
docker compose config --quiet
```

## 8. AWS Academy pendiente

El requisito de AWS no se ejecuta autom&#225;ticamente desde el repositorio. Para
la sustentaci&#243;n se debe:

1. Crear o iniciar una instancia EC2 en AWS Academy.
2. Instalar Docker y Docker Compose.
3. Clonar la rama `main`.
4. Configurar las variables de entorno de producci&#243;n.
5. Ejecutar `docker compose up -d --build`.
6. Abrir el puerto 80 en el Security Group.
7. Verificar la IP p&#250;blica y mantener la instancia encendida.

Tambi&#233;n queda pendiente conectar el servicio real del equipo aliado. La
simulaci&#243;n local permite demostrar el flujo mientras se obtiene ese contrato.

## 9. Relaci&#243;n con la r&#250;brica

| Criterio | Estado |
|---|---|
| Correcciones de la Entrega 1 | Implementadas en el flujo actual |
| Arquitectura con Django, Flask, Nginx y Broker | Implementada localmente |
| Servicio JSON propio | Implementado en Flask |
| API de terceros con Adapter | Implementada con clima real |
| Servicio aliado real | Pendiente de URL y contrato del otro equipo |
| Docker Compose | Implementado y validado |
| AWS Academy | Pendiente de ejecuci&#243;n manual |
| Redis/Celery | Implementado para notificaciones |
| UX e i18n | Implementados y auditados |
