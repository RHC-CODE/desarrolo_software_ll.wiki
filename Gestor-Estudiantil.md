# problema 

Un grupo de trabajo ha identificado la necesidad de gestionar la información de los estudiantes en un salón de clases, Actualmente, el registro y la organización de los datos se realizan manualmente, lo que dificulta la búsqueda y el ordenamiento de los estudiantes según diferentes criterios.
 
se reguiere una solución que permita almacenar un listado de estudiantes, en el cual cada estudiante tiene un nombre y una edad. Además, el sistema debe permitir agregar nuevos estudiantes, buscar estudiantes en la lista y ordenarlos según criterios específicos.
El equipo de desarrollo deberá definir los aspectos clave de la solución, tales como:
- Requerimientos funcionales y no funcionales.
- Atributos de calidad a priorizar.
- Arquitectura de software y decisiones de diseño.
-  Historias de usuario que representen las interacciones clave.
- ASR (Architecturally Significant Requirements) que impacten la arquitectura de la solución.
- El producto final deberá ser capaz de manejar la gestión de estudiantes de manera eficiente y escalable, considerando las mejores prácticas de diseño y desarrollo.




# 1. Requerimientos
## 1.1 Requerimientos Funcionales
ID | Descripción
-- | --
RF1 | Registrar nuevos estudiantes con nombre y edad.
RF2 | Asignar un ID único automáticamente a cada estudiante.
RF3 | Buscar estudiantes por nombre o ID.
RF4 | Filtrar estudiantes por edad.
RF5 | Ordenar estudiantes por nombre (ascendente/descendente).
RF6 | Ordenar estudiantes por edad (ascendente/descendente).
RF7 | Mostrar la lista completa de estudiantes.
RF8 | Exportar la lista de estudiantes en formato CSV.
RF9 | Eliminar estudiantes por ID.


## 1.2 Requerimientos No Funcionales
ID | Descripción
-- | --
RNF1 | El sistema debe ser escalable para manejar un número creciente de estudiantes.
RNF2 | Las operaciones de búsqueda y ordenamiento deben realizarse en menos de 1 segundo.
RNF3 | La interfaz debe ser intuitiva y fácil de usar.
RNF4 | El sistema debe estar disponible el 99% del tiempo.
RNF5 | Los datos de los estudiantes deben estar protegidos.
RNF6 | El código debe ser modular y bien documentado.

# 2. Atributos de Calidad
Prioridad | Atributo | Descripción
-- | -- | --
1 | Eficiencia | Optimizar el rendimiento de búsquedas y ordenamientos.
2 | Escalabilidad | Diseñar para manejar un crecimiento futuro.
3 | Usabilidad | Interfaz sencilla y accesible para usuarios no técnicos.
4 | Mantenibilidad | Código modular y bien documentado.
5 | Seguridad | Protección de datos de estudiantes.


# 3. Arquitectura y Diseño
## 3.1 Diagrama de Arquitectura
| Capa de Presentación | Capa de Lógica de Negocio | Capa de Datos (Base de Datos) |
|----------------------|---------------------------|-------------------------------|
| La interfaz de usuario y la interacción con el usuario. | Contiene las reglas y procesos que definen cómo se maneja la información y cómo se ejecutan las operaciones dentro de la aplicación. | Se encarga del almacenamiento y la gestión de la información. Aquí se encuentran las bases de datos y los mecanismos para acceder y manipular los datos. |

### Interacción entre Capas
- **Capa de Presentación** <--> **Capa de Lógica de Negocio**: La capa de presentación envía solicitudes a la capa de lógica de negocio y recibe respuestas para mostrar al usuario.
- **Capa de Lógica de Negocio** <--> **Capa de Datos**: La capa de lógica de negocio interactúa con la capa de datos para realizar operaciones de lectura y escritura en la base de datos.


## 3.2 Tecnologías
- Frontend: HTML, CSS, JavaScript (React o Angular).

- Backend: Python (Flask/Django), Java (Spring), o Node.js.

- Base de Datos: SQLite (pequeña escala) o PostgreSQL (escalabilidad).

- Almacenamiento en Memoria: Redis (optimización de búsquedas).

## 3.3 Patrones de Diseño
- Singleton: Para la conexión a la base de datos.

- Strategy: Para algoritmos de ordenamiento.

- Observer: Para notificar cambios en la lista.

# 4. Historias de Usuario
## 4.1 Agregar Estudiante
**Como** profesor,
**Quiero** agregar un nuevo estudiante,
**Para** mantener actualizada la lista.

**Criterios de Aceptación:**
- El sistema debe permitir ingresar nombre y edad.
- El sistema debe asignar un ID único automáticamente.

## 4.2 Buscar Estudiante
**Como** administrador,
**Quiero** buscar un estudiante por nombre,
**Para** acceder a su información.

**Criterios de Aceptación:**
- El sistema debe mostrar resultados en menos de 1 segundo.

## 4.3 Ordenar Estudiantes por Edad

**Como** profesor,
**Quiero** ordenar la lista de estudiantes por edad,
**Para** organizar actividades.

**Criterios de Aceptación:**
- El sistema debe permitir ordenar ascendente y descendentemente.

## 4.4 Eliminar Estudiante
**Como** administrador,
**Quiero** eliminar un estudiante,
**Para** mantener la lista actualizada.

**Criterios de Aceptación:**
- El sistema debe solicitar confirmación antes de eliminar.

# 5. ASR (Architecturally Significant Requirements)
ID | Descripción
-- | --
ASR1 | Escalabilidad: Manejar un crecimiento futuro sin cambios significativos.
ASR2 | Rendimiento: Búsquedas y ordenamientos eficientes con grandes volúmenes.
ASR3 | Seguridad: Protección de datos contra accesos no autorizados.
ASR4 | Mantenibilidad: Código modular y bien documentado.

# 6. Producto Final
El sistema final  nos permitirá:

- Agregar, buscar y eliminar estudiantes.

- Ordenar estudiantes por nombre o edad.

- Exportar la lista en formato CSV.

- Ser escalable y eficiente.

- Cumplir con los atributos de calidad priorizados.

# 7. Código de Ejemplo (Backend - Js)


 class Estudiante {
    constructor(id, nombre, edad) {
        this.id = id;
        this.nombre = nombre;
        this.edad = edad;
    }
}

 class GestorEstudiantes {
    constructor() {
        this.estudiantes = [];
    }

    agregarEstudiante(nombre, edad) {
        const id = this.estudiantes.length + 1;
        const estudiante = new Estudiante(id, nombre, edad);
        this.estudiantes.push(estudiante);
    }

    buscarPorNombre(nombre) {
        return this.estudiantes.filter(estudiante =>
            estudiante.nombre.toLowerCase().includes(nombre.toLowerCase())
        );
    }

    ordenarPorEdad(ascendente = true) {
        return this.estudiantes.sort((a, b) =>
            ascendente ? a.edad - b.edad : b.edad - a.edad
        );
    }

    eliminarEstudiante(id) {
        this.estudiantes = this.estudiantes.filter(estudiante => estudiante.id !== id);
    }
 }


# 8. Instrucciones de Uso
## 1. Agregar Estudiante:

- Ingresar nombre y edad.

- El sistema asignará un ID automáticamente.

## 2. Buscar Estudiante:

- Ingresar nombre o ID.

- El sistema mostrará los resultados.

## 3. Ordenar Estudiantes:

- Seleccionar criterio (nombre o edad) y orden (ascendente/descendente).

## 4. Eliminar Estudiante:

- Ingresar ID del estudiante.

- Confirmar la eliminación.


