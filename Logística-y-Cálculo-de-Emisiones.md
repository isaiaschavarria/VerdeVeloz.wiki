# 🚚 Módulo: Logística y Cálculo de Emisiones

## 1. Descripción
Este módulo es el núcleo del sistema. Se encarga de la inteligencia detrás de la asignación de vehículos y la medición del impacto ambiental de cada trayecto.

## 2. Especificación de Requerimientos

| Código | Requerimiento | Descripción Técnica | Prioridad |
| :--- | :--- | :--- | :--- |
| **REQ-LOG-01** | **Cálculo de Huella ($CO_2$)** | El sistema debe ejecutar la fórmula $E = D \times FE \times P$ al finalizar cada ruta. Debe integrar datos de distancia real recorridos vía GPS y el coeficiente de emisión del vehículo usado. | Alta |
| **REQ-LOG-02** | **Despacho Automatizado** | Motor de reglas que selecciona el vehículo con el menor Factor de Emisión disponible. Debe validar que la carga no exceda el 90% de la capacidad nominal del vehículo para optimizar el consumo. | Alta |
| **REQ-LOG-03** | **Monitoreo de Batería** | Interfaz en tiempo real que impide la asignación de rutas cuya distancia de ida y vuelta supere el 80% de la autonomía restante del vehículo eléctrico. | Media |

## 3. Seguridad del Módulo
* **REQ-SEC-LOG-01 (Integridad):** Las lecturas del odómetro digital y GPS deben firmarse digitalmente por el dispositivo del repartidor para evitar la manipulación de kilómetros recorridos.

## 4. Referencias (APA)
* Ministerio de Transporte. (2025). *Guía de factores de emisión para vehículos eléctricos y de combustión*. Imprenta Nacional.