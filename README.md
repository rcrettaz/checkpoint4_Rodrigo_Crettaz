# Pre-entrega Módulo 4: Integraciones Avanzadas, Gobernanza HITL y Contención de Bucles

**Curso:** AI Automation Advance — Coderhouse  
**Estudiante:** Rodrigo Crettaz  
**Proyecto:** Sistema Agéntico de Spare Parts — Galileo Technologies S.A.

---

## 1. Conectividad Segura y Mínimo Privilegio (3 Integraciones)

El Workflow Manager integra tres plataformas externas bajo el principio de **mínimo privilegio** (habilitando únicamente los permisos y operaciones requeridas por el flujo):

| Plataforma | Rol en la Arquitectura | Operaciones Configuradas |
| :--- | :--- | :--- |
| **Gmail** | Canal de entrada de solicitudes y salida supervisada (HITL). | `Trigger (On Message Received)` y `Draft -> Create` (sin envío automático). |
| **HubSpot** | CRM corporativo para gestión de clientes B2B y contactos. | `Contact -> Search` (lookup previo), `Create` y `Update`. |
| **Slack** | Canal interno de alertas operativas y observabilidad. | `Message -> Send` (notificación a Ventas / Pañol / Escalado). |

### Evidencia de Credenciales Activas en n8n
![Credenciales activas en n8n](./credenciales_n8n.jpg)

---

## 2. Contención de Bucles y Mitigación de Errores (409 / 400)

* **Compuerta Anti-Bucle (`IF - ¿Es auto-reply?`):**  
  Apenas ingresa un correo por `Gmail Trigger`, se evalúan las cabeceras y el remitente (`From` distinto a la casilla propia, exclusión de `no-reply`, `mailer-daemon` y `Auto-Submitted`). Si la condición detecta un correo automático o propio, deriva a un nodo `NoOp` (*Stop - Auto reply ignorado*) neutralizando bucles infinitos.
* **Mitigación de Errores `409` (Conflicto/Duplicado) y `400` (Bad Request):**  
  Antes de escribir en HubSpot, se valida que el `client_email` no esté vacío (evita `400`) y se ejecuta un nodo de búsqueda previa (`HubSpot - Search Contact` por email). Un nodo `IF - ¿Contacto existe?` bifurca hacia `Update` si ya existe o `Create` si es nuevo, eliminando errores `409`.

---

## 3. Gobernanza Operativa e Interfaz HITL (`Create Draft`)

Para garantizar supervisión humana (*Human-in-the-Loop*) antes de responder a un cliente externo con cotizaciones o plazos de entrega, el conector de salida de Gmail está configurado estrictamente en **`Resource: Draft` $\rightarrow$ `Operation: Create`**. De este modo, el agente redacta el borrador con los datos consolidados por los Workers, pero un operador humano debe revisar y aprobar el envío manualmente.
