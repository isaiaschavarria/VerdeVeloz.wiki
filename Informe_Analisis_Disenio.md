# Informe de Diseño de Software  
**Proyecto 1 – Plantilla Informe de Diseño de Software**  

**Código:** BISOFT_PL_IAS  
**Equipo:** [Nombre del equipo]  
**Última modificación:** [Fecha]  
**Revisado por:** [Nombre]  
**Aprobado por:** [Nombre]  
**Versión:** 1.0  

---

## Tabla de Contenidos  

1. Introducción  
2. Referencias  
3. Especificación de Diseño  
   - Diseño Gráfico  
   - Estructura de la Aplicación  
   - Mapa de Navegación  
   - Wireframes  
   - Estándares  
4. Anexos  

---

# 1. Introducción  

## 1.1 Propósito  

El presente documento tiene como propósito describir de manera detallada el diseño del sistema propuesto, incluyendo su estructura, estándares técnicos, diseño gráfico y navegación. Este informe servirá como guía para el desarrollo, implementación y mantenimiento del software.

## 1.2 Antecedentes  

El diseño del sistema surge como parte del Proyecto 1 del curso, con el objetivo de aplicar principios de ingeniería de software y diseño estructurado en el desarrollo de una aplicación web.

## 1.3 Audiencia  

Este documento está dirigido a:

- Equipo de desarrollo  
- Equipo de calidad  
- Coordinación del proyecto  
- Docentes evaluadores  

## 1.4 Visión General  

El documento se divide en las siguientes secciones principales:

- Especificación de diseño  
- Diseño gráfico  
- Estructura de la aplicación  
- Mapa de navegación  
- Wireframes  
- Estándares técnicos  

---

# 2. Referencias  

Las referencias se presentan en formato APA (7ª edición):

Beck, K. (2000). *Extreme programming explained: Embrace change*. Addison-Wesley.

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.

Pressman, R. S., & Maxim, B. R. (2020). *Software engineering: A practitioner’s approach* (9th ed.). McGraw-Hill.

Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.

World Wide Web Consortium (W3C). (2023). *HTML & CSS standards*. https://www.w3.org/

---

# 3. Especificación de Diseño  

La especificación de diseño contempla cuatro componentes principales:

1. Diseño gráfico  
2. Estructura de la aplicación  
3. Estándares  
4. Mapa de navegación  

---

## 3.1 Diseño Gráfico  

En esta sección se definen los lineamientos visuales del sistema.

### 3.1.1 Paleta de Colores  

- Color primario: [#XXXXXX]  
- Color secundario: [#XXXXXX]  
- Color de acento: [#XXXXXX]  
- Fondo principal: [#XXXXXX]  

### 3.1.2 Tipografía  

- Fuente principal: [Nombre de la fuente]  
- Fuente secundaria: [Nombre de la fuente]  
- Tamaño base: 16px  
- Encabezados:  
  - H1: 32px  
  - H2: 24px  
  - H3: 20px  

### 3.1.3 Imágenes y Recursos  

- Formatos permitidos: `.png`, `.jpg`, `.svg`  
- Tamaño máximo recomendado: 500KB  
- Resolución mínima: 72dpi  
- Íconos: estilo consistente (outline o solid)  

---

## 3.2 Estructura de la Aplicación  

Se define el estándar para la organización del proyecto.

### 3.2.1 Estructura de Carpetas  

![alt text](image.png)


### 3.2.2 Convenciones Generales  

- Separación clara entre lógica (JS), estructura (HTML) y presentación (CSS).  
- Modularización del código JavaScript.  
- Uso de nombres descriptivos y consistentes.  

---

## 3.3 Mapa de Navegación  

El mapa de navegación representa gráficamente las páginas del sistema y el flujo entre ellas.

### 3.3.1 Descripción  

El diagrama debe incluir:

- Página principal (Home)  
- Páginas secundarias  
- Flujo de navegación entre páginas  
- Accesos según tipo de usuario  

### 3.3.2 Herramientas sugeridas  

- https://slickplan.com/sitemap  
- https://writemaps.com/  
- https://octopus.do  

---

## 3.4 Wireframes  

En esta sección se presentan los wireframes correspondientes a cada página identificada en el mapa de navegación.

### 3.4.1 Definición  

Un wireframe representa la estructura visual básica de una página HTML sin diseño gráfico detallado.

### 3.4.2 Consideraciones  

- Cada wireframe corresponde a una funcionalidad.  
- Cada funcionalidad responde a un tipo de usuario específico.  
- Cada wireframe representa una página HTML distinta.  

Se deben incluir imágenes o diagramas de cada página propuesta.

---

## 3.5 Estándares  

En esta sección se establecen los estándares de nomenclatura y codificación para HTML, CSS y JavaScript.

### 3.5.1 Estándares CSS  

- Uso de clases en formato camelCase o kebab-case.  
- Evitar estilos en línea.  
- Separación por componentes.  

Ejemplos:

- `.btnEnviar`  
- `.txtInputNombre`  
- `.chkCatalogo`  

### 3.5.2 Estándares JavaScript  

#### Funciones  

- Formato camelCase.  
- Verbos descriptivos.  

Ejemplo:

- `obtenerDatosUsuario()`

#### Variables  

- camelCase  
- Nombres descriptivos  
- Evitar abreviaturas ambiguas  

#### Archivos JS  

- Nombre en minúscula  
- Separados por funcionalidad  
- Ejemplo: `usuario.js`, `catalogo.js`  

### 3.5.3 Estándares HTML  

#### Nomenclatura de Páginas  

- Minúsculas  
- Sin espacios  
- Separación con guiones  

Ejemplo:

- `index.html`  
- `registro-usuario.html`  

---

# 4. Anexos  

---

## 4.1 División del Documento – Grupo de 4  

| Apartado | Responsable |
|----------|------------|
| Diseño Gráfico | [Nombre] |
| Wireframes o Mockups | [Nombre] |
| Coordinación | [Nombre] |
| Estructura de la Aplicación | [Nombre] |
| Soporte | [Nombre] |
| Mapa de Navegación | [Nombre] |
| Calidad | [Nombre] |
| Estándares | [Nombre] |
| Desarrollo | [Nombre] |

---

## 4.2 División del Documento – Grupo de 5  

| Apartado | Responsable |
|----------|------------|
| Wireframes o Mockups | Coordinación |
| Diseño Gráfico | Soporte |
| Estándares | Desarrollo |
| Estructura de la Aplicación | Calidad 2 |
| Mapa de Navegación | Calidad 1 |

---

## 4.3 División del Documento – Grupo de 6  

| Apartado | Responsable |
|----------|------------|
| Estándares | Coordinación |
| Mapa de Navegación | Soporte 1 |
| Desarrollo | Soporte 2 |
| Estructura de la Aplicación | Calidad 2 |
| Diseño Gráfico | Calidad 1 |

---

# Referencias  

Beck, K. (2000). *Extreme programming explained: Embrace change*. Addison-Wesley.  

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.  

Pressman, R. S., & Maxim, B. R. (2020). *Software engineering: A practitioner’s approach* (9th ed.). McGraw-Hill.  

Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.  

World Wide Web Consortium (W3C). (2023). *HTML & CSS standards*. https://www.w3.org/  