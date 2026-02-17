# 📊 Módulo: Reportes y Cumplimiento Legal

## 1. Descripción
Genera la evidencia necesaria para que la empresa y los clientes puedan certificar sus ahorros de carbono ante entidades gubernamentales.

## 2. Especificación de Requerimientos

| Código | Requerimiento | Descripción Técnica | Prioridad |
| :--- | :--- | :--- | :--- |
| **REQ-REP-01** | **Certificado de Mitigación** | Generación de un PDF oficial por cada envío "Verde". Debe incluir: ID de pedido, g/CO2 ahorrados, vehículo utilizado y sello digital de la empresa. | Media |
| **REQ-REP-02** | **Dashboard Gubernamental** | Panel consolidado para administradores que exporta datos mensuales en formato .CSV y .JSON compatibles con la plataforma del Ministerio de Ambiente. | Baja |
| **REQ-REP-03** | **Visualización de Impacto** | Componente visual (gráficas) que muestra al usuario su "Bosque Virtual": el número de árboles equivalentes al carbono que ha ahorrado. | Media |

## 3. Seguridad del Módulo
* **REQ-SEC-REP-01 (Privacidad):** Los reportes exportados deben anonimizar los datos personales de los clientes, mostrando únicamente ID internos y métricas ambientales.

## 4. Referencias (APA)
* International Organization for Standardization. (2018). *ISO 14064-1: Inventarios de gases de efecto invernadero*.