# Resumen de la Entrega 1

## 1. Objetivo de la entrega

Se implemento el nucleo principal de Coworkhub y se expuso mediante una API REST usando Django REST Framework.

El diagrama contiene 9 clases y actualmente estan implementadas las 9:

- `Usuario`
- `Sede`
- `Espacio`
- `Reserva`
- `Resena`
- `Suscripcion`
- `Plan`
- `Pago`
- `Factura`

Esto representa un avance del 100% del diagrama entregado.

## 2.1. Capa de dominio

Las clases del diagrama se organizaron por modulos Django:

- `usuarios/`: contiene `Usuario`.
- `reservas/`: contiene `Sede`, `Espacio` y `Reserva`.
- `finanzas/`: contiene `Plan`, `Suscripcion`, `Pago` y `Factura`.
- `opiniones/`: contiene `Resena`.

Se utilizaron tipos adecuados como fechas, horas, decimales, enteros positivos, relaciones entre modelos, estados y opciones enumeradas.

Validaciones implementadas:

- La fecha inicial de una reserva debe ser menor que la fecha final.
- No se permiten reservas que se crucen en el mismo espacio y horario.
- La modalidad por suscripcion requiere una suscripcion activa.
- La calificacion de una resena debe estar entre 1 y 5.
- Los campos necesarios de una reserva se validan antes de guardarla.

## 2.2. Service Layer y SOLID

La logica de negocio se coloco en servicios y no en las vistas ni en los serializers.

- [reservas/services.py](reservas/services.py): crea reservas, valida disponibilidad, valida suscripciones y calcula el costo.
- [opiniones/services.py](opiniones/services.py): publica, edita y elimina resenas.
- [reservas/api_views.py](reservas/api_views.py): recibe la peticion, llama al serializer y al servicio, y devuelve la respuesta HTTP.
- [reservas/serializers.py](reservas/serializers.py): valida los datos de entrada y transforma la respuesta.

Esto aplica el principio de responsabilidad unica: cada archivo tiene una funcion concreta.

## 2.3. Django REST Framework

Se agrego Django REST Framework en la configuracion del proyecto.

La API utiliza `APIView` y tiene estos endpoints:

- `GET /api/reservas/`: lista las reservas del usuario autenticado.
- `POST /api/reservas/`: crea una reserva.
- `GET /api/reservas/<id>/`: consulta una reserva propia.

Serializers implementados:

- `ReservationCreateSerializer`: recibe y valida los datos.
- `ReservationSerializer`: devuelve la informacion de la reserva.

Codigos HTTP implementados:

- `201`: reserva creada correctamente.
- `400`: datos invalidos o incompletos.
- `404`: reserva inexistente o perteneciente a otro usuario.
- `409`: horario ocupado o suscripcion no disponible.

## 2.4. Patrones creacionales

### Builder

Se implemento en [reservas/domain/reservation_builder.py](reservas/domain/reservation_builder.py).

Se utiliza para construir una `Reserva` paso a paso, agregando usuario, espacio, fechas, modalidad y costo. Antes de crearla verifica los campos obligatorios y las fechas.

### Factory

Se implemento en [reservas/infra/factories.py](reservas/infra/factories.py).

La Factory permite seleccionar el calculador del costo de la reserva:

- Calculador real: usa las horas reservadas y el precio del espacio.
- Calculador mock: permite hacer pruebas sin usar el calculo real.

El servicio utiliza la Factory sin depender directamente de una implementacion concreta.

## 3. Entregables y documentacion

Se agregaron:

- Migraciones iniciales para todas las aplicaciones.
- `requirements.txt` con Django REST Framework.
- Pruebas automatizadas para creacion, validacion, conflicto y recurso inexistente.
- [README.md](README.md) con instrucciones, arquitectura, secuencia y API Gateway.
- [ENTREGA_1_CUMPLIMIENTO.md](ENTREGA_1_CUMPLIMIENTO.md) con la revision detallada.

## Verificacion

```text
python manage.py check  -> OK
python manage.py test   -> 4 tests OK
python manage.py migrate -> OK
```

## Respuesta corta para la sustentacion

La entrega cumple porque el sistema tiene las clases del diagrama organizadas por modulos, la logica de negocio esta separada en Services, la API utiliza DRF con APIViews y serializers, se manejan los codigos HTTP solicitados y se implementaron Builder y Factory para la creacion y el calculo de reservas.