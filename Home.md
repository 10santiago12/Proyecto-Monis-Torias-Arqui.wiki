## 1. Inicio / Presentación del proyecto

Este proyecto surge como respuesta a una necesidad frecuente dentro del entorno universitario:  
**la gestión eficiente de las monitorías académicas.**

Actualmente, los estudiantes enfrentan dificultades al momento de **reservar, gestionar y dar seguimiento a las monitorías**, lo que afecta la accesibilidad y organización del apoyo académico.  

Nuestra solución propone el desarrollo de una **plataforma web** que permita:  
- **Reservar monitorías** de forma rápida y sencilla.  
- **Consultar disponibilidad de tutores/monitores** en tiempo real.  
- **Asignar roles diferenciados** (estudiante, tutor y administrador).  
- **Facilitar la gestión administrativa**, reduciendo errores manuales y optimizando tiempos.  

El proyecto integra un **frontend en React.js** y un **backend en Node.js**, con servicios en la nube (Firebase) para la autenticación y almacenamiento de datos, asegurando **escalabilidad, mantenibilidad y seguridad**.  

En última instancia, este sistema busca **mejorar la experiencia de los estudiantes y tutores**, fomentando una interacción más organizada, transparente y eficiente en la programación de monitorías universitarias.

## 2. Fundamentos de Ingeniería de Software

La **Ingeniería de Software** aplica principios, métodos y buenas prácticas para construir sistemas que sean **fiables, escalables y fáciles de mantener**.  

En nuestro proyecto de **gestión de monitorías universitarias**, estos fundamentos permiten:  
- Asegurar **escalabilidad** ante picos de demanda (ej. semanas de parciales).  
- Favorecer la **mantenibilidad**, incorporando nuevas reglas de reserva sin romper el sistema.  
- Garantizar **seguridad y privacidad** de los datos de estudiantes y tutores.  
- Ofrecer una **experiencia de uso clara y accesible**.  

### Principios aplicados
- **SOLID:** separación de responsabilidades, extensibilidad, uso correcto de herencia, interfaces específicas y dependencia de abstracciones [oai_citation:0‡Módulo-2.-SOLID---Patrones-de-diseño.pdf](file-service://file-Y8J7GRZA5Q8jivkuZ3QZGY).  
- **Cohesión:** cada módulo cumple una función clara (ej. reservas, notificaciones, autenticación).  
- **Acoplamiento:** se busca que los módulos dependan lo menos posible entre sí, facilitando cambios o sustituciones tecnológicas.  

Estos principios nos permiten construir una plataforma **robusta, adaptable y sostenible** en el tiempo.

## 3. Diseño de software (Principios SOLID y patrones de diseño)

El diseño de la plataforma se apoya en principios de **diseño orientado a objetos** y en la aplicación de **SOLID**, lo que garantiza modularidad, claridad y facilidad de mantenimiento.  

### Principios SOLID
- **S (Single Responsibility):** cada clase tiene una sola responsabilidad (ej. un servicio de reservas no gestiona autenticación).  
- **O (Open/Closed):** el sistema está abierto a extensiones (nuevas reglas de reserva) sin modificar código ya probado.  
- **L (Liskov Substitution):** las clases derivadas (estudiante, tutor, admin) se pueden usar sin alterar el comportamiento de la clase base `Usuario`.  
- **I (Interface Segregation):** se crean interfaces específicas para cada rol, evitando dependencias innecesarias.  
- **D (Dependency Inversion):** los módulos dependen de abstracciones (ej. servicio de notificaciones), no de implementaciones concretas [oai_citation:0‡Módulo-2.-SOLID---Patrones-de-diseño.pdf](file-service://file-Y8J7GRZA5Q8jivkuZ3QZGY).  

### Patrones de diseño aplicados
- **Creacionales:**  
  - *Singleton*: para servicios únicos (ej. gestor de configuración).  
  - *Factory Method*: para crear objetos `Usuario` según el rol (estudiante, tutor, admin).  

- **Estructurales:**  
  - *DAO (Data Access Object)*: separación entre lógica de negocio y acceso a datos (ej. reservas en Firestore).  
  - *Adapter*: integración con servicios externos (notificaciones o calendarios).  
  - *Proxy*: control de acceso a recursos sensibles (ej. reportes administrativos).  

- **De comportamiento:**  
  - *Observer*: envío automático de notificaciones cuando se reserva o cancela una monitoría.  
  - *Strategy*: diferentes métodos de autenticación (Firebase, base de datos institucional, etc.). 

## 4. Implementación (estructura del código y enlaces explicativos)

La implementación de nuestro proyecto se diseñó con base en los principios SOLID y en el uso de patrones de diseño. Esto permitió construir un sistema modular, escalable y fácil de mantener, con una clara separación de responsabilidades entre las diferentes capas de la aplicación.

## Estructura general

El proyecto se divide en dos grandes partes:

### Frontend
- Componentes de React que conforman la interfaz de usuario
- Páginas principales:
  - Login
  - Dashboard del estudiante
  - Módulo del tutor
  - Módulo de administrador
- Componentes reutilizables (botones, formularios, etc.)
- Servicios que conectan con la API
- Hooks personalizados para el manejo del estado
- Configuración de Firebase

### Backend
- Lógica de negocio con Node.js y Express
- Elementos principales:
  - Controladores (procesan solicitudes del cliente)
  - Modelos (representan entidades de la base de datos)
  - Rutas (definen endpoints de la API)
  - Servicios (aplican patrones como DAO, Strategy u Observer)
- Carpeta de utilidades con funciones de apoyo
- Archivo principal que inicializa el servidor

## Principios SOLID aplicados

- **Principio de Responsabilidad Única**: Cada controlador, modelo o servicio cumple únicamente con una función específica
- **Principio Abierto/Cerrado**: Permite extender funcionalidades a través de interfaces sin modificar código existente
- **Inversión de Dependencias**: Se depende de abstracciones en lugar de implementaciones concretas

## Patrones de diseño utilizados

- **DAO (Data Access Object)**: Para separar la lógica de acceso a datos de la lógica de negocio
- **Factory Method**: Para crear entidades de forma flexible según el contexto
- **Observer**: Para manejar notificaciones y actualizaciones en tiempo real
- **Strategy**: Para permitir diferentes métodos de autenticación (Firebase, credenciales locales, etc.)

## Fuentes de referencia

Para guiar la implementación se consultaron varias fuentes fundamentales:
- Documentación oficial de React
- Guía de autenticación de Firebase
- Framework Express.js
- Materiales sobre patrones de diseño en JavaScript

## 5. Análisis técnico (cohesión, acoplamiento, atributos de calidad)

El análisis técnico de nuestra solución se centra en tres aspectos fundamentales:
1. Cohesión
2. Acoplamiento
3. Atributos de calidad del software

Estos elementos son clave para asegurar que el sistema no solo cumpla con los requerimientos funcionales, sino que también sea mantenible, escalable y confiable a lo largo del tiempo.

## Cohesión

En nuestro diseño se buscó alcanzar una **alta cohesión**, lo que significa que:
- Cada módulo del sistema cumple con una responsabilidad bien definida
- Todas las funciones dentro de un módulo están directamente relacionadas con su tarea principal

**Ejemplos concretos:**
- Los controladores se enfocan únicamente en recibir solicitudes y coordinar respuestas
- Los servicios encapsulan la lógica de negocio
- Los modelos representan exclusivamente entidades de datos

**Beneficios:**
- Facilita el entendimiento del código
- Permite realizar modificaciones localizadas sin afectar otras partes del sistema

## Acoplamiento

Se trabajó para mantener un **bajo acoplamiento** entre los distintos módulos, lo que implica:
- Mínima dependencia entre componentes
- Capacidad de modificar componentes de forma aislada

**Estrategias aplicadas:**
- Uso de interfaces claramente definidas
- Aplicación de patrones de diseño (DAO, Strategy)
- Respeto a los principios SOLID

**Ventajas obtenidas:**
- Posibilidad de modificar/reemplazar componentes (ej: servicio de autenticación) sin alterar el sistema completo
- Mayor flexibilidad arquitectónica
- Facilita la integración de nuevas funcionalidades

## Atributos de calidad

El proyecto considera los siguientes atributos de calidad:

| Atributo       | Implementación                                                                 |
|----------------|--------------------------------------------------------------------------------|
| Mantenibilidad | Código modular y claro, cambios localizados sin riesgo de efectos colaterales  |
| Escalabilidad  | Arquitectura preparada para incorporar nuevos módulos o funcionalidades        |
| Reusabilidad   | Componentes y servicios diseñados para múltiples contextos dentro de la app    |
| Fiabilidad     | Separación clara de responsabilidades + pruebas unitarias en módulos críticos  |
| Flexibilidad   | Patrones de diseño que permiten adaptación a nuevas necesidades sin reestructuraciones mayores |

## 6. Créditos y roles del equipo

El desarrollo de este proyecto fue posible gracias al compromiso y la colaboración de los tres integrantes del equipo, quienes asumieron diferentes responsabilidades para garantizar el éxito de la solución.

## Integrantes del equipo y roles

### Luis Mario Ramírez  
**Rol:** Líder de Proyecto y Desarrollador Backend  
**Responsabilidades:**  
- Coordinación general del proyecto  
- Definición de la arquitectura del sistema  
- Desarrollo de lógica de negocio con Node.js/Express  
- Implementación de:  
  - Controladores  
  - Servicios  
  - Patrones de diseño (DAO, Strategy)  

### Santiago Urrego  
**Rol:** Desarrollador Frontend y Tester  
**Responsabilidades:**  
- Diseño y construcción de interfaz de usuario en React  
- Priorización de usabilidad y experiencia del usuario  
- Realización de:  
  - Pruebas unitarias  
  - Pruebas integrales  
- Garantía de calidad y fiabilidad del sistema  

### Santiago Gutiérrez  
**Rol:** Gestor de Base de Datos y Documentación  
**Responsabilidades:**  
- Diseño y administración de base de datos  
- Gestión de datos de:  
  - Usuarios  
  - Sesiones  
  - Roles  
- Elaboración de:  
  - Documentación técnica  
  - Soporte gráfico  
  - Wiki del proyecto  

## Colaboración
El equipo trabajó bajo una metodología ágil, con:
- Reuniones diarias de sincronización  
- Revisiones semanales de avances  
- Retrospectivas para mejora continua  
- Reparto flexible de tareas según necesidades del proyecto