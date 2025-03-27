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

## Atributos de Calidad Priorizados

  Fiabilidad: Resultados matemáticamente precisos

  Usabilidad: Interfaz clara y fácil de usar

  Mantenibilidad: Código bien estructurado y documentado

  Extensibilidad: Fácil adición de nuevas funcionalidades

  Robustez: Manejo adecuado de entradas inválidas y casos extremos


## Definición de ASR's
Enfoque modular:

Cada operación encapsulada en su propia función

Facilita mantenimiento y extensión

Impacto: Estructura de código organizada en componentes independientes


## Escenarios de Calidad
### 1. Escenario de Rendimiento
Estímulo: Usuario ingresa números de 10 dígitos

Respuesta: Programa responde en <1s

Medida: Tiempo de ejecución para operaciones con números grandes

### 2. Escenario de Disponibilidad
Estímulo: Entrada inválida del usuario

Respuesta: Muestra mensaje de error y continúa funcionando

Medida: 100% disponibilidad durante interacción

###  3. Escenario de Modificación
Estímulo: Requerimiento para añadir operación de potencia

Respuesta: Nueva operación implementable en <15 minutos

Medida: Tiempo requerido para implementación y pruebas



## Justificación de Decisiones Arquitectónicas
### Enfoque modular:

Operaciones encapsuladas en funciones independientes

Beneficios: Facilita mantenimiento y extensión

### Validación de entradas:

Implementación robusta para prevenir errores

Beneficios: Mayor estabilidad y experiencia de usuario

### Manejo de errores:

Captura de excepciones específicas

Mensajes claros para el usuario

Beneficios: Mayor robustez del sistema

### Interfaz de usuario simple:

Menú intuitivo y guiado

Beneficios: Reducción de curva de aprendizaje

### Extensibilidad:

Estructura que permite añadir operaciones sin modificar núcleo

Beneficios: Adaptabilidad a futuros requerimientos
