# CoWorkHub — Diseño del Núcleo de Negocio (Domain Design)

## 1. El Business Case (Nicho de Mercado)

- [ ] **Definición Clara**: ¿El proyecto tiene un nombre y un nicho específico? *(Ej: "HydraParts: Marketplace de Repuestos" en lugar de "Tienda Virtual")*.

**CoWorkHub: Plataforma Inteligente para Reserva de Espacios de Coworking**

CoWorkHub está dirigido a Freelancers, Emprendedores, Empresas pequeñas, Equipos de trabajo remoto y Estudiantes universitarios que necesitan reservar espacios de trabajo por horas o por días de manera rápida y segura.

- [ ] **Transaccionalidad**: ¿El sistema permite un flujo completo de compra, reserva o suscripción? *(Si no hay transacción, no hay lógica de negocio compleja para el semestre)*.

El sistema sí tiene un flujo de negocio completo.

**Flujo del usuario:**

1. El usuario crea una cuenta.
2. Busca un espacio disponible.
3. Consulta disponibilidad según fecha y hora.
4. Selecciona el espacio.
5. Realiza la reserva.
6. Paga en línea.
7. Recibe la confirmación.
8. Utiliza el espacio.
9. Finalmente puede dejar una calificación.

Este proceso cumple con el requisito de tener una transacción completa de reserva y pago.

Adicionalmente, el modelo de suscripción mensual agrega un segundo flujo transaccional para el usuario que reserva, que le permite reservar espacios sin pagar por cada reserva individual mientras la suscripción esté activa:

1. El usuario elige suscribirse a un plan (Básico, Profesional o Empresarial).
2. Paga la suscripción mensual.
3. Mientras la suscripción esté activa, puede reservar los espacios que desee sin que se genere un Pago adicional por cada reserva.
4. Si el usuario no tiene una suscripción activa, cada reserva individual sí genera su propio Pago (pago por uso).
5. Cada mes la suscripción se renueva automáticamente, generando su propio Pago de renovación (independiente de cualquier reserva).

- [ ] **Propuesta de Valor**: ¿Qué problema resuelve el sistema? *(Esto define los Atributos de Calidad de la Slide 5)*.

Actualmente muchos espacios de coworking gestionan las reservas mediante llamadas telefónicas, mensajes de WhatsApp o procesos manuales, lo que genera errores, reservas duplicadas y poca visibilidad sobre la disponibilidad.

CoWorkHub centraliza la administración de espacios permitiendo consultar disponibilidad en tiempo real, realizar reservas y pagos en línea, gestionar cancelaciones y ofrecer una mejor experiencia tanto para los clientes como para los administradores.

### Modelo de monetización

CoWorkHub genera ingresos principalmente mediante suscripciones mensuales de los usuarios que reservan espacios, con planes escalonados (Básico, Profesional y Empresarial) que definen beneficios como reservas ilimitadas, prioridad de horarios o acceso a espacios premium. Un usuario con suscripción activa no paga por cada reserva individual: el costo ya está cubierto por la mensualidad. Los usuarios sin suscripción vigente pueden seguir reservando bajo un modelo de pago por uso, generando un Pago independiente por cada reserva. Esto combina un ingreso recurrente y predecible (suscripciones) con un ingreso transaccional ligado al uso ocasional de la plataforma.

---

## 2. El Modelo de Dominio (Diagrama de Clases)

<img width="1281" height="743" alt="image" src="https://github.com/user-attachments/assets/25265666-7cd5-4a29-a3ba-1d8bfd72b533" />

---

## 3. El "Strangler Test" (Visión a Futuro)

- [ ] **Modularidad Inicial**: ¿Es posible identificar visualmente qué grupo de clases pertenecen a "Ventas" y cuáles a "Logística/Inventario"?

### Modularidad

El proyecto puede dividirse claramente en módulos:

**Gestión de usuarios**
- Usuario

**Gestión de reservas**
- Reserva
- Espacio
- Sede

**Gestión financiera**
- Pago
- Factura
- Suscripción
- Plan

**Gestión de opiniones**
- Reseña

Esto facilita que cada módulo evolucione de forma independiente.

- [ ] **Bajo Acoplamiento**: ¿Existen clases que "hacen de todo" o el conocimiento está distribuido? *(Evitar la "God Class")*.

Cada clase tiene una responsabilidad específica:

- **Usuario** administra la información del cliente.
- **Espacio** gestiona la disponibilidad.
- **Reserva** controla el proceso de reserva.
- **Pago** procesa las transacciones.
- **Factura** genera los comprobantes.
- **Reseña** administra las opiniones de los usuarios.
- **Sede** organiza los espacios físicos.

No existe una clase que concentre toda la lógica del sistema, evitando una *God Class*.

- [ ] **Independencia de Framework**: ¿El diagrama se puede entender sin saber que usarán Django? *(No debe haber menciones a HttpRequest, Models.py, etc.)*.

El modelo de dominio se describe únicamente con conceptos del negocio (Usuario, Espacio, Reserva, Pago, Factura, etc.) y no depende de tecnologías específicas como Django. Esto permite comprender el funcionamiento del sistema sin hacer referencia a elementos técnicos como `models.py`, `HttpRequest` o controladores, cumpliendo con el criterio del checklist.