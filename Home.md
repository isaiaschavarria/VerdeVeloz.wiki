# 📚 Especificación de Requerimientos: Proyecto VerdeVeloz

Este documento describe detalladamente los requerimientos funcionales, de seguridad y no funcionales para el sistema de gestión de logística sostenible.

---

## 1. Requerimientos Funcionales (REQ-F)

| Código | Nombre del Requerimiento | Descripción Detallada | Prioridad |
| :--- | :--- | :--- | :--- |
| **REQ-F-001** | **Motor de Cálculo de Emisiones** | El sistema deberá calcular automáticamente la huella de carbono ($CO_2$) de cada envío utilizando la variable de distancia de la API de mapas, el peso del paquete registrado y el factor de emisión ($FE$) del vehículo asignado. El resultado debe expresarse en gramos de $CO_2$. | Alta |
| **REQ-F-002** | **Algoritmo de Asignación Verde** | El sistema debe filtrar la flota disponible y asignar automáticamente el vehículo con el menor factor de emisión que cumpla con las restricciones de peso (kg) y volumen ($m^3$) del pedido. En caso de empate, se priorizará el vehículo con mayor nivel de batería. | Alta |
| **REQ-F-003** | **Gestión de Eco-Bonos** | El sistema debe comparar la ruta ecológica seleccionada contra una ruta de referencia (vehículo de combustión). Si el ahorro es superior al 30%, se debe emitir un código de descuento único ligado a la cuenta del usuario, notificándole el beneficio de manera inmediata. | Media |
| **REQ-F-004** | **Billetera de Beneficios** | Interfaz que permite al usuario visualizar su saldo de puntos, el histórico de CO2 ahorrado y la conversión de puntos a moneda local. Debe permitir la redención parcial o total durante el proceso de checkout, validando que el descuento no exceda el límite establecido por el negocio. | Media |
| **REQ-F-005** | **Generación de Certificados** | Módulo encargado de generar un documento PDF descargable tras cada entrega exitosa. El documento debe contener el resumen del impacto ambiental mitigado y un código QR que apunte a la transacción en la base de datos para auditorías externas. | Baja |

---

## 2. Requerimientos de Seguridad (REQ-S)

| Código | Nombre del Requerimiento | Descripción Detallada | Tipo |
| :--- | :--- | :--- | :--- |
| **REQ-S-001** | **Autenticación Robusta (MFA)** | Todo acceso al panel administrativo y a la aplicación de repartidores debe ser validado mediante un segundo factor de autenticación (OTP vía SMS o App de Autenticación) para prevenir el acceso no autorizado a datos sensibles de logística. | Acceso |
| **REQ-S-002** | **Protección de Datos (GDPR)** | El sistema debe cifrar los Datos de Identificación Personal (PII) de los clientes, como nombres y direcciones de entrega, utilizando el estándar AES-256. Estos datos solo serán visibles para el repartidor durante la ventana de tiempo activa de la entrega. | Privacidad |
| **REQ-S-003** | **Prevención de Fraude en Rutas** | El sistema debe implementar una validación de "Geofencing". Si las coordenadas GPS del dispositivo del repartidor se desvían más de 500 metros de la ruta optimizada sin justificación, el sistema debe marcar el cálculo de ahorro de carbono como "En Revisión". | Integridad |
| **REQ-S-004** | **Auditoría de Transacciones** | Creación de un registro de auditoría (log) inalterable que almacene cada cambio en el saldo de Eco-Bonos de los usuarios, incluyendo ID de transacción, marca de tiempo y el origen de la modificación para evitar la inflación artificial de puntos. | Auditoría |

---

## 3. Requerimientos No Funcionales (REQ-NF)

| Código | Atributo | Especificación Técnica |
| :--- | :--- | :--- |
| **REQ-NF-001** | **Disponibilidad** | El sistema debe garantizar un tiempo de actividad (Uptime) del 99.9%, permitiendo operaciones de entrega las 24 horas del día, los 7 días de la semana. |
| **REQ-NF-002** | **Latencia de Respuesta** | El tiempo de respuesta del motor de cálculo de rutas y emisiones no debe exceder los 2.0 segundos bajo una carga normal de 500 peticiones concurrentes. |
| **REQ-NF-003** | **Persistencia de Datos** | El sistema debe realizar copias de seguridad incrementales cada 6 horas y una copia completa cada 24 horas en un servidor geográficamente distribuido. |

---

## 4. Referencias (APA)

* VerdeVeloz Logistics. (2024). *Manual de estándares para la gestión de huella de carbono en transporte urbano*. Editorial TechSostenible.
* International Organization for Standardization. (2018). *ISO 14064-1:2018. Gases de efecto invernadero*. https://www.iso.org/standard/66453.html
* Sommerville, I. (2011). *Ingeniería de Software* (9na ed.). Pearson Educación.