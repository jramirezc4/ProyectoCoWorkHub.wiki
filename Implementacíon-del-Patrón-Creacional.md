# Implementación del Patrón Creacional en Coworkhub

## Funcionalidad elegida

Se seleccionó **Crear Reserva** por ser el flujo con más reglas de negocio: validación de fechas, disponibilidad del espacio, verificación de suscripción y cálculo del costo.

## Flujo de capas

<img width="1059" height="506" alt="image" src="https://github.com/user-attachments/assets/7d0b3597-5a3d-42fd-8276-27c9ec3a5388" />


## Qué hace cada parte

- **Vista CBV**: recibe el request, valida el formulario y llama al servicio.
- **Service Layer**: coordina el flujo completo y aplica la lógica de negocio.
- **Builder**: construye la Reserva paso a paso y valida que no esté incompleta o inconsistente.
- **Factory**: decide si se usa un cálculo real o simulado según la variable de entorno `COWORKHUB_COST_CALCULATOR`.

## Evidencia de código para mostrar al profesor

1. [reservas/views.py](../reservas/views.py)
2. [reservas/services.py](../reservas/services.py)
3. [reservas/domain/reservation_builder.py](../reservas/domain/reservation_builder.py)
4. [reservas/infra/factories.py](../reservas/infra/factories.py)
5. [reservas/forms.py](../reservas/forms.py)
6. [reservas/urls.py](../reservas/urls.py)

## Justificación del diseño

- La vista queda pequeña y con una sola responsabilidad.
- La lógica no vive en la vista.
- El Builder evita crear objetos inválidos.
- La Factory permite cambiar comportamiento sin tocar el servicio.
