# 1. Introducción

# Tabla de contenidos
- [2. Propósito](#2-propósito)
- [3. Ámbito del Sistema](#3-ámbito-del-sistema)
    * [3.1. Descripción de la industria y del cliente](#31-descripción-de-la-industria-y-del-cliente)
    * [3.2. Problema a resolver](#32-problema-a-resolver)
    * [3.3. Objetivos primarios](#33-objetivos-primarios)
    * [3.4. Objetivos secundarios](#34-objetivos-secundarios)
    * [3.5. Restricciones o limitaciones del sistema](#35-restricciones-o-limitaciones-del-sistema)

<p></p>
# 2. Propósito
<p></p>
# 3. Ámbito del Sistema
<p></p>
## 3.1. Descripción de la industria y del cliente


## 3.2. Problema a resolver


## 3.3. Objetivos primarios


## 3.4. Objetivos secundarios


## 3.5. Restricciones o limitaciones del sistema

# 4. Definiciones o Acrónimos
# 5. Referencias

# 6. Perspectiva del Producto

## 6.1. Requerimientos
### 6.1.1. 💰 Módulo: Programa de Fidelización "Eco-Bono"
### Descripción
Módulo orientado al cliente final con el objetivo de incentivar comportamientos de compra sostenibles mediante un sistema de recompensas y gamificación.

### Especificación de Requerimientos

| Código | Requerimiento | Descripción Técnica | Prioridad |
| :--- | :--- | :--- | :--- |
| **REQ-BON-01** | **Lógica de Calificación** | El sistema debe comparar el ahorro de emisiones contra un "escenario base" (camioneta diésel). Si el ahorro es $>30\%$, el estado del pedido cambia a "Eco-Eligible". | Alta |
| **REQ-BON-02** | **Gestión de Billetera** | El sistema debe mantener un ledger (libro contable) de puntos por usuario. Los puntos deben tener una fecha de caducidad de 12 meses tras su emisión. | Media |
| **REQ-BON-03** | **Redención en Checkout** | El sistema debe tener integración con la pasarela de pagos para aplicar descuentos basados en puntos. Debe validar que el usuario posea el saldo suficiente antes de procesar el pago. | Alta |

### Seguridad del Módulo
* **REQ-SEC-BON-01 (No Repudio):** Cada redención de puntos debe generar un log con la dirección IP y el ID de sesión del usuario para auditorías en caso de reclamos por fraude.

### 6.1.2. 🚚 Módulo: Logística y Cálculo de Emisiones

### Descripción
Este módulo es el núcleo del sistema. Se encarga de la inteligencia detrás de la asignación de vehículos y la medición del impacto ambiental de cada trayecto.

### Especificación de Requerimientos

| Código | Requerimiento | Descripción Técnica | Prioridad |
| :--- | :--- | :--- | :--- |
| **REQ-LOG-01** | **Cálculo de Huella ($CO_2$)** | El sistema debe ejecutar la fórmula $E = D \times FE \times P$ al finalizar cada ruta. Debe integrar datos de distancia real recorridos vía GPS y el coeficiente de emisión del vehículo usado. | Alta |
| **REQ-LOG-02** | **Despacho Automatizado** | El sistema debe tener un motor de reglas que selecciona el vehículo con el menor Factor de Emisión disponible. Debe validar que la carga no exceda el 90% de la capacidad nominal del vehículo para optimizar el consumo. | Alta |
| **REQ-LOG-03** | **Monitoreo de Batería** | El sistema debe proveer una interfaz en tiempo real que impida la asignación de rutas cuya distancia de ida y vuelta supere el 80% de la autonomía restante del vehículo eléctrico. | Media |

## Seguridad del Módulo
* **REQ-SEC-LOG-01 (Integridad):** Las lecturas del odómetro digital y GPS deben firmarse digitalmente por el dispositivo del repartidor para evitar la manipulación de kilómetros recorridos.


### 6.1.3.  📊 Módulo: Reportes y Cumplimiento Legal

### Descripción
Genera la evidencia necesaria para que la empresa y los clientes puedan certificar sus ahorros de carbono ante entidades gubernamentales.

### Especificación de Requerimientos

| Código | Requerimiento | Descripción Técnica | Prioridad |
| :--- | :--- | :--- | :--- |
| **REQ-REP-01** | **Certificado de Mitigación** | El sistema debe garantizar la generación de un PDF oficial por cada envío "Verde". Este debe incluir: ID de pedido, g/CO2 ahorrados, vehículo utilizado y sello digital de la empresa. | Media |
| **REQ-REP-02** | **Dashboard Gubernamental** | El sistema debe ofrecer un panel consolidado para administradores que exporta datos mensuales en formato .CSV y .JSON compatibles con la plataforma del Ministerio de Ambiente. | Baja |
| **REQ-REP-03** | **Visualización de Impacto** | El sistema debe tener un componente visual (gráficas) que muestra al usuario su "Bosque Virtual": el número de árboles equivalentes al carbono que ha ahorrado. | Media |

### Seguridad del Módulo
* **REQ-SEC-REP-01 (Privacidad):** Los reportes exportados deben anonimizar los datos personales de los clientes, mostrando únicamente ID internos y métricas ambientales.
