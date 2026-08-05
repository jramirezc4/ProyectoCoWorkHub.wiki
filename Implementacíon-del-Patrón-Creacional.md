# Implementación del Patrón Creacional en Coworkhub

## Funcionalidad elegida

Se seleccionó **Crear Reserva** por ser el flujo con más reglas de negocio: validación de fechas, disponibilidad del espacio, verificación de suscripción y cálculo del costo.

## Flujo de capas

<svg viewBox="0 0 1300 660" xmlns="http://www.w3.org/2000/svg" font-family="Consolas, 'Courier New', monospace">
  <defs>
    <marker id="arrow" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth">
      <path d="M0,0 L0,6 L9,3 z" fill="#374151"/>
    </marker>
  </defs>
  <rect width="1300" height="660" fill="#ffffff"/>
  <text x="650" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#111827" font-family="Arial, sans-serif">Flujo de Capas — CoWorkHub (Creación de Reserva)</text>

  <!-- ===================== LAYER ZONES ===================== -->
  <g>
    <rect x="40" y="160" width="260" height="150" rx="10" fill="#eef2ff" stroke="#6366f1" stroke-width="2" stroke-dasharray="6,4"/>
    <text x="55" y="182" font-size="13" font-weight="bold" fill="#4338ca" font-family="Arial, sans-serif">Capa: Presentación</text>

    <rect x="340" y="160" width="260" height="150" rx="10" fill="#ecfdf5" stroke="#10b981" stroke-width="2" stroke-dasharray="6,4"/>
    <text x="355" y="182" font-size="13" font-weight="bold" fill="#047857" font-family="Arial, sans-serif">Capa: Aplicación</text>

    <rect x="640" y="70" width="280" height="340" rx="10" fill="#fffbeb" stroke="#d97706" stroke-width="2" stroke-dasharray="6,4"/>
    <text x="655" y="92" font-size="13" font-weight="bold" fill="#b45309" font-family="Arial, sans-serif">Capa: Construcción</text>

    <rect x="960" y="70" width="280" height="340" rx="10" fill="#f5f3ff" stroke="#8b5cf6" stroke-width="2" stroke-dasharray="6,4"/>
    <text x="975" y="92" font-size="13" font-weight="bold" fill="#6d28d9" font-family="Arial, sans-serif">Estrategias de Costeo</text>

    <rect x="640" y="440" width="280" height="160" rx="10" fill="#f9fafb" stroke="#6b7280" stroke-width="2" stroke-dasharray="6,4"/>
    <text x="655" y="462" font-size="13" font-weight="bold" fill="#374151" font-family="Arial, sans-serif">Capa: Persistencia</text>
  </g>

  <!-- ===================== ARROWS ===================== -->
  <g stroke="#374151" stroke-width="1.7" fill="none" marker-end="url(#arrow)">
    <line x1="280" y1="235" x2="358" y2="235"/>
    <line x1="580" y1="220" x2="658" y2="150"/>
    <line x1="580" y1="250" x2="658" y2="345"/>
    <line x1="900" y1="330" x2="978" y2="150"/>
    <line x1="900" y1="345" x2="978" y2="345"/>
    <line x1="780" y1="190" x2="780" y2="468"/>
  </g>

  <g font-size="12" fill="#111827" font-family="Arial, sans-serif" font-style="italic">
    <text x="290" y="228">usa</text>
    <text x="590" y="195">arma con</text>
    <text x="590" y="290">selecciona vía</text>
    <text x="905" y="220">crea</text>
    <text x="905" y="337">crea</text>
    <text x="788" y="330">persiste</text>
  </g>

  <!-- ===================== NODES ===================== -->

  <!-- VIEW -->
  <g>
    <rect x="60" y="190" width="220" height="90" fill="#ffffff" stroke="#111827" stroke-width="1.5"/>
    <rect x="60" y="190" width="220" height="28" fill="#c7d2fe" stroke="#111827" stroke-width="1.5"/>
    <text x="170" y="209" text-anchor="middle" font-size="13" font-weight="bold" font-family="Arial, sans-serif">CreateReservationView</text>
    <text x="170" y="240" text-anchor="middle" font-size="11" fill="#374151" font-family="Arial, sans-serif">«CBV»</text>
    <text x="170" y="258" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">Recibe la solicitud HTTP</text>
    <text x="170" y="272" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">de creación de reserva</text>
  </g>

  <!-- SERVICE -->
  <g>
    <rect x="360" y="190" width="220" height="90" fill="#ffffff" stroke="#111827" stroke-width="1.5"/>
    <rect x="360" y="190" width="220" height="28" fill="#a7f3d0" stroke="#111827" stroke-width="1.5"/>
    <text x="470" y="209" text-anchor="middle" font-size="13" font-weight="bold" font-family="Arial, sans-serif">ReservationService</text>
    <text x="470" y="240" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">Orquesta la creación:</text>
    <text x="470" y="256" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">pide el costo, arma la</text>
    <text x="470" y="272" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">reserva y la guarda</text>
  </g>

  <!-- BUILDER -->
  <g>
    <rect x="660" y="100" width="240" height="90" fill="#ffffff" stroke="#111827" stroke-width="1.5"/>
    <rect x="660" y="100" width="240" height="28" fill="#fde68a" stroke="#111827" stroke-width="1.5"/>
    <text x="780" y="119" text-anchor="middle" font-size="13" font-weight="bold" font-family="Arial, sans-serif">ReservationBuilder</text>
    <text x="780" y="150" text-anchor="middle" font-size="11" fill="#374151" font-family="Arial, sans-serif">«Builder»</text>
    <text x="780" y="168" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">Ensambla el objeto Reserva</text>
    <text x="780" y="182" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">paso a paso</text>
  </g>

  <!-- FACTORY -->
  <g>
    <rect x="660" y="300" width="240" height="90" fill="#ffffff" stroke="#111827" stroke-width="1.5"/>
    <rect x="660" y="300" width="240" height="28" fill="#fcd34d" stroke="#111827" stroke-width="1.5"/>
    <text x="780" y="319" text-anchor="middle" font-size="12.5" font-weight="bold" font-family="Arial, sans-serif">ReservationCostCalculatorFactory</text>
    <text x="780" y="350" text-anchor="middle" font-size="11" fill="#374151" font-family="Arial, sans-serif">«Factory»</text>
    <text x="780" y="368" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">Decide qué calculador</text>
    <text x="780" y="382" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">de costo instanciar</text>
  </g>

  <!-- MOCK -->
  <g>
    <rect x="980" y="100" width="240" height="80" fill="#ffffff" stroke="#111827" stroke-width="1.5"/>
    <rect x="980" y="100" width="240" height="28" fill="#ddd6fe" stroke="#111827" stroke-width="1.5"/>
    <text x="1100" y="119" text-anchor="middle" font-size="12.5" font-weight="bold" font-family="Arial, sans-serif">MockReservationCostCalculator</text>
    <text x="1100" y="150" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">Costo simulado</text>
    <text x="1100" y="166" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">(pruebas / desarrollo)</text>
  </g>

  <!-- REAL -->
  <g>
    <rect x="980" y="300" width="240" height="80" fill="#ffffff" stroke="#111827" stroke-width="1.5"/>
    <rect x="980" y="300" width="240" height="28" fill="#c4b5fd" stroke="#111827" stroke-width="1.5"/>
    <text x="1100" y="319" text-anchor="middle" font-size="12.5" font-weight="bold" font-family="Arial, sans-serif">RealReservationCostCalculator</text>
    <text x="1100" y="350" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">Costo real</text>
    <text x="1100" y="366" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">(producción)</text>
  </g>

  <!-- RESERVA DATASTORE (cylinder) -->
  <g>
    <path d="M660,490 L660,565 A120,14 0 0 0 900,565 L900,490 A120,14 0 0 0 660,490 Z" fill="#e5e7eb" stroke="#111827" stroke-width="1.5"/>
    <ellipse cx="780" cy="490" rx="120" ry="14" fill="#f3f4f6" stroke="#111827" stroke-width="1.5"/>
    <text x="780" y="530" text-anchor="middle" font-size="14" font-weight="bold" font-family="Arial, sans-serif">Reserva</text>
    <text x="780" y="548" text-anchor="middle" font-size="10.5" fill="#4b5563" font-family="Arial, sans-serif">(persistida en BD)</text>
  </g>

  <g font-family="Arial, sans-serif" font-size="12" fill="#4b5563">
    <text x="40" y="630">La Factory permite intercambiar el cálculo de costo (Mock ↔ Real) sin cambiar el Service ni la View — principio de Inversión de Dependencias.</text>
  </g>
</svg>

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
