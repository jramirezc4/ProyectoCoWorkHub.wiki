# Entrega 2: migraciÃ³n a microservicios, integraciÃ³n y resiliencia

## 1. Objetivo

Esta entrega evoluciona el monolito Django de la primera entrega hacia una
arquitectura hÃ­brida. Se extrae el cÃ¡lculo de cotizaciones a Flask, se
centraliza el trÃ¡fico con Nginx, se agrega procesamiento asÃ­ncrono con
Redis/Celery y se incorpora una integraciÃ³n externa mediante el patrÃ³n
Adapter.

La implementaciÃ³n local estÃ¡ lista para demostraciÃ³n con Docker Compose. El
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
| `django_web` | AplicaciÃ³n principal, autenticaciÃ³n, reservas, suscripciones, pagos simulados, reseÃ±as y administraciÃ³n | `8000` interno |
| `flask_cost_service` | Microservicio extraÃ­do para cÃ¡lculo de cotizaciones y endpoint JSON aliado de demostraciÃ³n | `5000` interno |
| `nginx` | API Gateway y proxy inverso para el cliente | `80` |
| `db` | Persistencia PostgreSQL | `5432` interno |
| `redis` | Message Broker y backend de resultados | `6379` interno |
| `celery_worker` | Procesamiento de tareas en segundo plano | interno |

El archivo [docker-compose.yml](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/docker-compose.yml) usa health checks para
esperar a PostgreSQL, Redis y Flask antes de iniciar los servicios que
dependen de ellos.

## 3. PatrÃ³n Strangler

La funcionalidad de cotizaciÃ³n fue aislada progresivamente del monolito:

1. Django conserva el flujo de reserva y sus reglas de negocio.
2. Flask calcula el costo mediante `POST /api/v2/cotizaciones/`.
3. Django consume Flask a travÃ©s de HTTP.
4. Nginx enruta el trÃ¡fico del microservicio sin exponer detalles internos.

El microservicio Flask estÃ¡ implementado en
[cost_service/app.py](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/cost_service/app.py). Esta separaciÃ³n permite
reemplazar o escalar el cÃ¡lculo sin modificar la aplicaciÃ³n completa.

## 4. Servicios e integraciÃ³n

### Servicio a proveer

Flask expone respuestas JSON para:

- `GET /health/`
- `POST /api/v2/cotizaciones/`
- `GET /api/v2/servicio-aliado/`

El Ãºltimo endpoint es una simulaciÃ³n local del formato que entregarÃ­a el
equipo aliado. La integraciÃ³n real queda pendiente hasta recibir su URL y
contrato JSON.

### Servicio a consumir

La pantalla `/espacios/` consulta informaciÃ³n de sedes y espacios desde
Django y muestra disponibilidad, hora local y clima. El consumo HTTP del
servicio aliado simulado se conserva en
[integraciones/ally_client.py](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/integraciones/ally_client.py) para la
demostraciÃ³n del contrato.

### API de terceros y Adapter

[integraciones/adapters.py](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/integraciones/adapters.py) define la
abstracciÃ³n `WeatherProvider` y sus implementaciones:

- `WttrWeatherAdapter`: consulta real a `wttr.in`, sin API key.
- `HttpWeatherAdapter`: proveedor configurable mediante variable de entorno.
- `DemoWeatherAdapter`: solo para pruebas explÃ­citas.

Para MedellÃ­n se consultan coordenadas exactas (`6.2442,-75.5812`) y se
muestra el clima real en `/espacios/`. Si el proveedor no responde, la
interfaz informa que el clima no estÃ¡ disponible.

## 5. ComunicaciÃ³n asÃ­ncrona

Al confirmar una reserva, Django envÃ­a la tarea
`send_reservation_confirmation` al broker Redis. Celery procesa la tarea y
crea una notificaciÃ³n persistida para el usuario.

Componentes relacionados:

- [coworkhub/celery.py](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/coworkhub/celery.py)
- [core/tasks.py](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/core/tasks.py)
- [core/models.py](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/core/models.py)

La tarea puede observarse en los logs:

```powershell
docker compose logs -f celery_worker
```

## 6. Interfaz, usabilidad e internacionalizaciÃ³n

Se revisaron los flujos de registro, inicio de sesiÃ³n, reservas, pagos,
suscripciones, cancelaciones, reseÃ±as y administraciÃ³n. La auditorÃ­a estÃ¡
documentada en [Auditoria-UX-UI.md](Auditoria-UX-UI).

La interfaz incluye:

- formularios con etiquetas, ayudas y mensajes de error;
- navegaciÃ³n responsive;
- selector de idioma espaÃ±ol/inglÃ©s;
- reservas en intervalos de una hora y formato de 24 horas;
- disponibilidad de espacios por sede;
- tarjetas de pago y factura simuladas.

Las traducciones se gestionan con gettext en
[locale/es/LC_MESSAGES/django.po](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/locale/es/LC_MESSAGES/django.po) y
[locale/en/LC_MESSAGES/django.po](https://github.com/jramirezc4/ProyectoCoWorkHub/blob/main/locale/en/LC_MESSAGES/django.po).

## 7. EjecuciÃ³n local

### Requisitos

- Docker Desktop con Compose.
- Git.

### Arranque

```powershell
docker compose up --build -d
docker compose ps
```

La aplicaciÃ³n queda disponible en `http://localhost/`.

Rutas Ãºtiles:

| Ruta | FunciÃ³n |
|---|---|
| `/` | PÃ¡gina principal |
| `/espacios/` | Sedes, salas, disponibilidad, hora y clima |
| `/reservas/crear/` | Crear reserva por horas completas |
| `/pagos/suscripciones/` | Planes y suscripciones simuladas |
| `/admin/` | AdministraciÃ³n de usuarios, sedes, espacios, reservas y finanzas |

Cuenta administrativa local:

- Correo: `admin@demo.com`
- ContraseÃ±a: `password123`

Tarjeta de demostraciÃ³n:

- NÃºmero: `4242 4242 4242 4242`
- Vencimiento: `12/30`
- CVV: `123`

### ValidaciÃ³n

```powershell
docker compose exec django_web python manage.py check
docker compose exec django_web python manage.py test
docker compose config --quiet
```

## 8. AWS Academy pendiente

El requisito de AWS no se ejecuta automÃ¡ticamente desde el repositorio. Para
la sustentaciÃ³n se debe:

1. Crear o iniciar una instancia EC2 en AWS Academy.
2. Instalar Docker y Docker Compose.
3. Clonar la rama `main`.
4. Configurar las variables de entorno de producciÃ³n.
5. Ejecutar `docker compose up -d --build`.
6. Abrir el puerto 80 en el Security Group.
7. Verificar la IP pÃºblica y mantener la instancia encendida.

TambiÃ©n queda pendiente conectar el servicio real del equipo aliado. La
simulaciÃ³n local permite demostrar el flujo mientras se obtiene ese contrato.

## 9. RelaciÃ³n con la rÃºbrica

| Criterio | Estado |
|---|---|
| Correcciones de la Entrega 1 | Implementadas en el flujo actual |
| Arquitectura con Django, Flask, Nginx y Broker | Implementada localmente |
| Servicio JSON propio | Implementado en Flask |
| API de terceros con Adapter | Implementada con clima real |
| Servicio aliado real | Pendiente de URL y contrato del otro equipo |
| Docker Compose | Implementado y validado |
| AWS Academy | Pendiente de ejecuciÃ³n manual |
| Redis/Celery | Implementado para notificaciones |
| UX e i18n | Implementados y auditados |

