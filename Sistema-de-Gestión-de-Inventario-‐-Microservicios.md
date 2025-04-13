# Sistema de Gestión de Inventario
## Descripción
Sistema basado en microservicios para gestión de inventario con:
- Servicio de Productos (Node.js/TypeScript)
- Servicio de Cálculo (Python)
- Comunicación HTTP entre servicios
- Persistencia en JSON

## Requerimientos Funcionales

| ID | Descripción | Estado |
|----|------------|--------|
| RF01 | _**Registro de productos:**_ El sistema debe permitir registrar productos con nombre, código único, precio unitario y cantidad. | ✅ |
| RF02 | **_Consulta y actualización:_** El sistema debe permitir consultar y actualizar productos existentes. | ✅ |
| RF03 | _**Cálculo automático:**_ El sistema debe calcular automáticamente el valor total del inventario de un producto (precio × cantidad). | ✅ |
| RF04 | _**Separación de responsabilidades:**_ El cálculo del valor total debe estar separado del servicio que gestiona los productos.| ✅ |
| RF05 | **_Comunicación entre servicios:_** Los servicios deben comunicarse entre sí por medio de peticiones HTTP. | ✅ |

## Requerimientos No Funcionales

| ID | Descripción | Estado |
|----|------------|--------|
| RNF01 | _**Arquitectura basada en microservicios:**_ El sistema debe estar dividido en servicios independientes. | ✅ |
| RNF02 | **_Rendimiento:_** La respuesta a cada petición debe tardar menos de 1 segundos. | ✅ |
| RNF03 | _**Contenerización:**_ Debe usar Docker para la implementación y orquestación de los servicios. | ✅ |
| RNF04 | _**Pruebas unitarias:**_ Debe incluir pruebas unitarias para validar las funcionalidades principales. | ✅ |
| RNF05 | _**Persistencia simulada:**_ Debe simular persistencia con archivos JSON en lugar de una base de datos real. | ✅ |

## Historias de Usuario

### HU1 - Registro de Producto
**Como** usuario  
**Quiero** registrar un nuevo producto con precio y cantidad  
**Para** llevar control del inventario

**Criterios de Aceptación:**
- [ ] POST /api/products crea nuevo producto
- [ ] Valida campos obligatorios
- [ ] Genera código único

### HU2 - Consulta de Producto
**Como** usuario  
**Quiero** consultar información de producto por código  
**Para** verificar su estado

### HU3 - Actualización de Producto
**Como** usuario  
**Quiero** actualizar precio o cantidad  
**Para** mantener información actualizada

### HU4 - Cálculo de Valor Total
**Como** sistema   
**Quiero** calcular el valor total de inventario automáticamente cada vez que se actualice un producto  
**Para** reflejar los cambios correctamente


## Atributos de Calidad y Requerimientos Arquitectónicamente Significativos (ASRs)


### 1. Mantenibilidad
**Descripción:**  
El sistema está diseñado con una clara separación de responsabilidades entre los diferentes servicios para facilitar su mantenimiento.

**Implementación:**
- Separación entre servicio de productos y servicio de cálculo
- Código modular y documentado
- Pruebas unitarias para cada componente
- Estructura de código consistente



# Diagrama UML del Sistema de Inventario

## Diagrama de Componentes

```mermaid
graph TD
    subgraph "Servicio de Productos (Node.js/TypeScript)"
        A[Registrar Producto]
        B[Actualizar Producto]
        C[Consultar Producto]
        D[(Almacenamiento\nproducts.json)]
    end

    subgraph "Servicio de Cálculo (Python)"
        E[Calcular Valor Total]
    end

    A -->|HTTP POST| E
    B -->|HTTP POST| E
    A --> D
    B --> D
    C --> D

    style A fill:#e8f5e9,stroke:#43a047
    style B fill:#e8f5e9,stroke:#43a047
    style C fill:#e8f5e9,stroke:#43a047
    style D fill:#f3e5f5,stroke:#8e24aa
    style E fill:#fff3e0,stroke:#fb8c00