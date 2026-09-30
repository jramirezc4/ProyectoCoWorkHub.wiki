
## 1. Descripción del taller
Coworkhub es una plataforma de gestión de espacios de coworking desarrollada inicialmente como un monolito en Django. El sistema administra usuarios, sedes, espacios, reservas, suscripciones, finanzas y opiniones.

En este taller se aplicó el **Strangler Pattern** para extraer una única funcionalidad del monolito: la generación de cotizaciones para las reservas. La nueva funcionalidad se implementó como un microservicio independiente en Flask, se desplegó junto con Django mediante Docker Compose y se publicó a través de Nginx.
La migración es incremental: Django mantiene la autenticación, la disponibilidad, las suscripciones y la persistencia de las reservas, mientras que Flask se encarga exclusivamente del cálculo del costo.

## 2. Análisis del monolito
Antes de extraer una funcionalidad se analizaron los principales módulos del sistema:

| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento con Django y BD | Decisión |
|---|---|---|---|---|
| Usuarios y autenticación | Media | Bajo | Alto | Mantener en Django |
| Reservas y disponibilidad | Media | Medio | Muy alto | Mantener en Django |
| Opiniones | Baja | Bajo | Medio | Mantener en Django |
| Cotización de reservas | Alta | Medio | Bajo | **Estrangular con Flask** |

### 2.1. Justificación de la selección
La cotización fue seleccionada porque tiene reglas de negocio independientes: recibe un precio por hora y un rango de fechas, calcula las horas cobradas y devuelve un valor total. No necesita acceder directamente a la base de datos ni conocer los modelos de Django.

Además, las reglas tarifarias pueden cambiar con mayor frecuencia que la autenticación o la persistencia de reservas. Al separarla se obtiene un servicio stateless que puede evolucionar y escalar de forma independiente sin modificar el núcleo transaccional del monolito.
No se extrajeron usuarios ni reservas porque están fuertemente acoplados a la autenticación, las suscripciones, la disponibilidad, las transacciones y la base de datos SQLite.

## 3. Arquitectura propuesta
La arquitectura final está compuesta por tres servicios:

1. **Django:** monolito principal. Administra usuarios, autenticación, espacios, reservas, disponibilidad y persistencia.
2. **Flask cost-service:** microservicio responsable de calcular cotizaciones y responder JSON.
3. **Nginx:** reverse proxy y punto de entrada único para el cliente. Decide a qué servicio enviar cada petición.

```mermaid
flowchart LR
  Cliente[Cliente / navegador] --> Nginx[Nginx :80]
  Nginx -->|/api/v2/cotizaciones/| Flask[Flask cost-service :5000]
  Nginx -->|/api/v1/ y /api/| Django[Django :8000]
  Nginx -->|/accounts/ y /reservas/| Django
  Django --> SQLite[(SQLite)]
  Django -.->|HTTP JSON| Flask
```

El cliente no necesita conocer los puertos internos de los contenedores. Solo consume `http://localhost` y Nginx enruta cada URL según su prefijo.
## 4. Microservicio Flask

El microservicio se encuentra en `cost_service/app.py` y expone los siguientes endpoints:

| Método | Endpoint | Propósito |
|---|---|---|
| GET | `/health/` | Verificar disponibilidad del servicio |
| POST | `/api/v2/cotizaciones/` | Calcular el costo de una reserva |

### 4.1. Entrada esperada
```json
{
  "precio_por_hora": "25000.00",
  "fecha_inicio": "2026-09-01T09:00:00Z",
  "fecha_fin": "2026-09-01T11:00:00Z"
}
```

### 4.2. Respuesta exitosa
```json
{
  "costo_total": "50000.00",
  "horas_cobradas": "2.00",
  "moneda": "COP"
}
```

La lógica valida que el cuerpo sea un objeto JSON, que el precio sea numérico y no negativo, y que la fecha final sea posterior a la fecha inicial. Las horas se calculan con una tarifa mínima de una hora.
### 4.3. Manejo de errores

Los errores de entrada se responden con HTTP `400` y una estructura uniforme:

```json
{
  "error": {
    "code": 400,
    "message": "fecha_fin debe ser posterior a fecha_inicio."
  }
}
```

Los errores inesperados son registrados por Flask y se responden con HTTP `500` sin exponer detalles internos:

```json
{
  "error": {
    "code": 500,
    "message": "Error interno al calcular la cotización."
  }
}
```

## 5. Contenedorización con Docker

Se creó un Dockerfile independiente para el microservicio en `cost_service/Dockerfile`. El contenedor utiliza Python 3.12, instala las dependencias de Flask y ejecuta Gunicorn en el puerto interno `5000`.

El `docker-compose.yml` orquesta:
| Servicio | Responsabilidad | Puerto interno |
|---|---|---|
| `django_web` | Aplicación monolítica | `8000` |
| `flask_cost_service` | Cotizaciones | `5000` |
| `nginx` | Entrada y ruteo | `80` |

La comunicación entre contenedores usa los nombres de servicio de Docker. Django puede localizar el microservicio con:

```text
COWORKHUB_COST_SERVICE_URL=http://flask_cost_service:5000/api/v2/cotizaciones/
```

### 5.1. Ejecución

Desde la raíz del repositorio:

```powershell
docker compose up --build -d
docker compose ps
```

La aplicación queda disponible en:

```text
http://localhost/
```

Para detener los contenedores:

```powershell
docker compose down
```

## 6. Orquestación del tráfico con Nginx

Nginx mantiene las rutas del monolito y agrega la ruta estrangulada para Flask:

```nginx
location /api/v2/cotizaciones/ {
  proxy_pass http://flask_cost_service;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
}

location /api/v1/ {
  proxy_pass http://django_web;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
}

location / {
  proxy_pass http://django_web;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
}
```

El orden de las rutas permite que `/api/v2/cotizaciones/` llegue a Flask, mientras que `/api/v1/`, `/api/`, `/accounts/`, `/reservas/` y el resto de rutas continúan llegando a Django.

## 7. Flujo de una cotización

```mermaid
sequenceDiagram
  actor Cliente
  participant Nginx
  participant Flask as cost-service
  participant Django

  Cliente->>Nginx: POST /api/v2/cotizaciones/
  Nginx->>Flask: Reenvía JSON
  Flask->>Flask: Valida fechas y precio
  Flask->>Flask: Calcula horas y costo
  Flask-->>Nginx: JSON + HTTP 200
  Nginx-->>Cliente: Respuesta de cotización
  Note over Django: Las rutas legacy continúan funcionando en el monolito
```

El servicio de costos no accede a SQLite. Esta decisión reduce el acoplamiento y evita duplicar la autoridad sobre reservas y disponibilidad.

## 8. Evidencia y pruebas

Se validaron los siguientes escenarios:

| Prueba | Resultado esperado | Resultado obtenido |
|---|---:|---:|
| Cotización válida de dos horas | HTTP `200` | Aprobada |
| Rango de fechas inválido | HTTP `400` | Aprobada |
| Creación de reserva válida | HTTP `201` | Aprobada |
| Reserva solapada | HTTP `409` | Aprobada |
| Payload inválido de reserva | HTTP `400` | Aprobada |
| Reserva inexistente | HTTP `404` | Aprobada |
| Ruta de cotización mediante Nginx | Servicio Flask alcanzable | Aprobada |

Comandos de verificación:

```powershell
python manage.py check
python manage.py test
```

Prueba directa del microservicio mediante la entrada pública de Nginx:

```powershell
curl.exe -X POST http://localhost/api/v2/cotizaciones/ `
  -H "Content-Type: application/json" `
  -d '{"precio_por_hora":"25000.00","fecha_inicio":"2026-09-01T09:00:00Z","fecha_fin":"2026-09-01T11:00:00Z"}'
```

## 9. Impacto esperado

- **Menor acoplamiento:** el cálculo de precios no depende de modelos Django ni de SQLite.
- **Escalabilidad independiente:** el servicio de cotizaciones puede replicarse sin replicar todo el monolito.
- **Evolución más rápida:** las reglas tarifarias pueden modificarse y desplegarse de forma aislada.
- **Resiliencia:** los errores del cálculo tienen respuestas JSON estructuradas y no exponen detalles internos.
- **Migración progresiva:** las funcionalidades no migradas continúan funcionando en Django mediante las rutas existentes.

Como trabajo futuro se podrían agregar timeout y reintentos en la comunicación Django-Flask, observabilidad distribuida, autenticación entre servicios y una base de datos administrada para producción.

## 10. Git Flow y trazabilidad

Para una entrega colaborativa ordenada, los cambios deben organizarse en commits pequeños y semánticos, por ejemplo:

```text
feat: agregar microservicio Flask de cotizaciones
feat: configurar ruteo de cotizaciones en Nginx
build: orquestar Django y Flask con Docker Compose
test: cubrir cotizaciones válidas y errores de entrada
docs: documentar migración con Strangler Pattern
```

La entrega final debe incluir el enlace al repositorio de GitHub y, si el equipo trabajó con ramas, la evidencia de integración de la rama de la funcionalidad hacia la rama principal.

## 11. Conclusión

La funcionalidad de cotización fue extraída del monolito Django y convertida en un microservicio Flask independiente. Docker Compose permite ejecutar los servicios de forma conjunta y Nginx actúa como punto de entrada, dirigiendo cada solicitud al componente correspondiente.

La solución aplica el Strangler Pattern porque conserva las rutas y responsabilidades existentes mientras incorpora gradualmente una nueva implementación aislada. De esta forma, el sistema puede evolucionar sin realizar una reescritura completa ni interrumpir el funcionamiento del monolito.
# Migracion a Microservicios (Strangler Pattern)

## Modulo estrangulado: cotizacion de reservas

Coworkhub mantiene en Django la autenticacion, disponibilidad, suscripciones y persistencia de reservas. Se extrae el calculo de costo porque es una responsabilidad independiente, puede cambiar por reglas tarifarias y no necesita consultar la base de datos para producir una cotizacion.

## Matriz de decision

| Modulo | Consumo de recursos | Frecuencia de cambio | Acoplamiento | Decision |
|---|---|---|---|---|
| Usuarios y autenticacion | Bajo | Media | Alto | Mantener en Django |
| Reservas y disponibilidad | Medio | Media | Muy alto: modelos y transacciones | Mantener en Django |
| Opiniones | Bajo | Baja | Medio | Mantener en Django |
| Cotizacion de reservas | Medio | Alta: reglas tarifarias | Bajo: recibe datos JSON | Estrangular con Flask |

**Justificacion:** el precio por hora y las reglas de cobro pueden evolucionar sin modificar la transaccion principal de reservas. El nuevo servicio es stateless, responde JSON y puede escalar de forma independiente. Django conserva la autoridad sobre disponibilidad y persiste el costo retornado por Flask.

## Separacion tecnica

- Flask expone `POST /api/v2/cotizaciones/` y `GET /health/`.
- El endpoint recibe `precio_por_hora`, `fecha_inicio` y `fecha_fin`.
- Las entradas invalidas devuelven `400` con `{ "error": { "code": 400, "message": "..." } }`.
- Django usa `COWORKHUB_COST_SERVICE_URL` para activar el calculador remoto.
- Sin esa variable, el Factory conserva el calculador local para desarrollo y pruebas aisladas.
- El microservicio no accede a SQLite ni conoce los modelos Django.

## Topologia

```mermaid
flowchart LR
    Cliente --> Nginx[Nginx :80]
    Nginx -->|/api/v2/cotizaciones/| Flask[Flask cost-service :5000]
    Nginx -->|/api/v1/ y /api/| Django[Django monolito :8000]
    Django --> SQLite[(SQLite)]
    Django -->|JSON HTTP| Flask
```

## Ejecucion

```powershell
docker compose up --build
```

La URL publica es `http://localhost`. Las rutas legacy continúan en Django y la ruta estrangulada se enruta a Flask:

```powershell
curl -X POST http://localhost/api/v2/cotizaciones/ `
  -H "Content-Type: application/json" `
  -d '{"precio_por_hora":"25000.00","fecha_inicio":"2026-09-01T09:00:00Z","fecha_fin":"2026-09-01T11:00:00Z"}'
```

Respuesta esperada:

```json
{
  "costo_total": "50000.00",
  "horas_cobradas": "2.00",
  "moneda": "COP"
}
```