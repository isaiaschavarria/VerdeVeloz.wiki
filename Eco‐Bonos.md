# 💰 Módulo: Programa de Fidelización "Eco-Bono"

## 1. Descripción
Módulo orientado al cliente final con el objetivo de incentivar comportamientos de compra sostenibles mediante un sistema de recompensas y gamificación.

## 2. Especificación de Requerimientos

| Código | Requerimiento | Descripción Técnica | Prioridad |
| :--- | :--- | :--- | :--- |
| **REQ-BON-01** | **Lógica de Calificación** | El sistema debe comparar el ahorro de emisiones contra un "escenario base" (camioneta diésel). Si el ahorro es $>30\%$, el estado del pedido cambia a "Eco-Eligible". | Alta |
| **REQ-BON-02** | **Gestión de Billetera** | El sistema debe mantener un ledger (libro contable) de puntos por usuario. Los puntos deben tener una fecha de caducidad de 12 meses tras su emisión. | Media |
| **REQ-BON-03** | **Redención en Checkout** | Integración con la pasarela de pagos para aplicar descuentos basados en puntos. Debe validar que el usuario posea el saldo suficiente antes de procesar el pago. | Alta |

## 3. Seguridad del Módulo
* **REQ-SEC-BON-01 (No Repudio):** Cada redención de puntos debe generar un log con la dirección IP y el ID de sesión del usuario para auditorías en caso de reclamos por fraude.

## 4. Referencias (APA)
* Doe, J. (2023). *Gamificación y Sostenibilidad: Incentivos verdes en el e-commerce*. Software Insights Journal.