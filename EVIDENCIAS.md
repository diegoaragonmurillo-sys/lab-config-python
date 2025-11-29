# Evidencias de ejecución - Laboratorio 15

## Ejecución en diferentes entornos

### Entorno DEV (por defecto)

### Entorno TEST

### Entorno PROD

## Gestión de ramas en Git
- Rama principal: **master** 
- Rama de características: **feature/versionado**
- Merge exitoso de feature/versionado a master

## Reflexión final

### ¿Qué aprendimos sobre separar configuración y código?
Aprendí que separar la configuración del código permite mayor flexibilidad y seguridad. Podemos cambiar el comportamiento de la aplicación sin modificar el código fuente, lo que es esencial para diferentes entornos como desarrollo, pruebas y producción.

### ¿Qué pasaría si producción usa parámetros equivocados?
Causaria graves problemas por ejemplo segun vi exposición de datos sensibles, errores en producción, o incluso caídas del sistema. Por ejemplo, si en producción estuviera activado el modo debug, se podrían mostrar errores internos a los usuarios finales por ello considero que es crucial tener configuraciones separadas y verificarlas.

### ¿Cómo ayuda Git a mantener el orden del proyecto?
Git permite controlar versiones, trabajar en características sin afectar el código principal por ejemplo como vimos usando ramas, y mantener un historial de cambios que facilita la identificación y corrección de errores. El CHANGELOG ayuda a documentar los cambios entre versiones.
