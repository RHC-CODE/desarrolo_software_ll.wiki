# 1. Requerimientos Funcionales
## Requerimientos Funcionales
ID | Descripción
-- | --
RF01 | Realizar operaciones básicas (suma, resta, multiplicación, división) sin usar operadores aritméticos
RF02 | Interactuar con el usuario mediante stdin/stdout
RF03 | Manejar entrada de datos numéricos
RF04 | Procesar operaciones de forma cíclica sin reiniciar
RF05 | Mostrar resultados claramente
RF06 | Permitir salida controlada del programa

## Requerimientos No Funcionales

ID | Descripción
-- | --
RF01 | Extensibilidad para nuevas operaciones
RF02 | Validación de entradas
RF03 | Manejo de errores 
RF04 | Código limpio y mantenible
RF05 | Documentación adecuada
RF06 | Pruebas unitarias y funcionales
RF07 | Versionamiento con Git

# 2. Atributos de Calidad Priorizados

*   **Fiabilidad**: Resultados matemáticamente precisos

*   **Usabilidad**: Interfaz clara y fácil de usar

*   **Mantenibilidad**: Código bien estructurado y documentado

*   **Extensibilidad**: Fácil adición de nuevas funcionalidades

*   **Robustez**: Manejo adecuado de entradas inválidas y casos extremos


# 3. Definición de ASR's
 **Enfoque modular:** Cada operación encapsulada en su propia función Facilita mantenimiento y extensión 
_**Impacto:**_ Estructura de código organizada en componentes independientes


# 4. Escenarios de Calidad
* Escenario de Rendimiento

 _Estímulo: Usuario ingresa números de 10 dígito_
 _Respuesta: Programa responde en <1s_
 _Medida: Tiempo de ejecución para operaciones con números grandes_

* Escenario de Disponibilidad

_Estímulo: Entrada inválida del usuario_
_Respuesta: Muestra mensaje de error y continúa funcionando_
_Medida: 100% disponibilidad durante interacción_

 * Escenario de Modificación

_Estímulo: Requerimiento para añadir operación de potencia_
_Respuesta: Nueva operación implementable en <15 minutos_
_Medida: Tiempo requerido para implementación y pruebas_



#5. Justificación de Decisiones Arquitectónicas
### Enfoque modular:

* Operaciones encapsuladas en funciones independientes

* Beneficios: Facilita mantenimiento y extensión

### Validación de entradas:

* Implementación robusta para prevenir errores

* Beneficios: Mayor estabilidad y experiencia de usuario

### Manejo de errores:

* Captura de excepciones específicas

* Mensajes claros para el usuario

* Beneficios: Mayor robustez del sistema

### Interfaz de usuario simple:

* Menú intuitivo y guiado

* Beneficios: Reducción de curva de aprendizaje

### Extensibilidad:

Estructura que permite añadir operaciones sin modificar núcleo

Beneficios: Adaptabilidad a futuros requerimientos
