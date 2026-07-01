# 🎨 Documentación de Frontend: [Nombre del Proyecto]

## 🎯 Propósito General

Este repositorio contiene el código fuente del cliente web (Frontend) para la plataforma [Nombre del Proyecto]. Está construido utilizando una arquitectura basada en características (*Feature-Driven*) y un enfoque modular escalable con **[Framework Base, ej. Angular 18]**.

---

## 🛠️ 1. Setup y Configuración Local

Para levantar el entorno de desarrollo local, sigue esta secuencia de pasos:

### Requisitos Previos

* **Runtime:** Node.js ([Versión recomendada, ej. v18 LTS o superior]).
* **Gestor de Paquetes:** [ej. npm / yarn / pnpm].
* **Herramienta de Línea de Comandos (CLI):** [Indicar si requiere CLI global, ej. Angular CLI instalado vía npm install -g @angular/cli].

### Configuración Rápida

#### 1. Clonar el repositorio y navegar al directorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd [nombre-directorio-frontend]
```

#### 2. Instalar las dependencias del proyecto

```bash
[Comando de instalación, ej. npm install]
```

#### 3. Variables de Entorno y Configuración

La aplicación utiliza constantes de configuración para conectarse con los servicios del servidor (Backend).

* Asegúrate de crear o revisar el archivo de configuración de entorno en la ruta `[Ruta del archivo de entorno, ej. src/environments/environment.ts]`.

* Configura la propiedad del endpoint de la API apuntando hacia tu servidor local o de desarrollo (`[ej. http://localhost:8080/api/v1]`).

#### 4. Ejecución del Servidor de Desarrollo

```bash
[Comando de arranque local, ej. npm run start o ng serve]
```

Una vez levantado, abre tu navegador en la ruta [`ej. http://localhost:4200`].

#### Scripts Clave (`package.json`)

* `npm run start`: Levanta el servidor local con recarga en vivo (Live Reload).

* `npm run build`: Compila y genera los artefactos optimizados y minificados para el despliegue en producción.

## 🗄️ 2. Estructura de Carpetas y Arquitectura (Feature-Sliced Design)

Para garantizar un desarrollo escalable y ordenado, el código fuente (dentro de `src/app/`) se organiza siguiendo la metodología **Feature-Sliced Design (FSD)**. Esta arquitectura divide la aplicación en capas jerárquicas, donde las capas superiores pueden importar a las inferiores, pero nunca a la inversa.

📁 app/ (Inicialización y Configuración Global)
La capa más alta. Contiene todo lo necesario para arrancar la aplicación y configuraciones de infraestructura globales que afectan a todo el proyecto.

* `providers/`: Proveedores globales de estado o configuraciones centrales.

* `routing/`: Enrutador principal de la aplicación.

* `styles/`: Estilos globales y variables.

* Nota: Aquí se ubican los interceptores HTTP globales y los guards de nivel raíz que antes vivían en un directorio `core/`.

📁 pages/ (Páginas y Vistas)
Son los puntos de entrada de las rutas de navegación. Las páginas no contienen lógica de negocio compleja; su única responsabilidad es la composición de elementos de las capas inferiores (Widgets y Features) para armar una vista completa.

* Ejemplo de estructura: `pages/[nombre-pagina]/ui/` (donde reside el componente principal de la vista).

📁 widgets/ (Bloques de Interfaz Compuestos)
Elementos visuales estructurales e independientes que agrupan varias características y entidades. Reemplaza al antiguo directorio `layout/`.

* Contiene componentes de armazón (Shells) como barras de navegación (Navbars), barras laterales (Sidebars), encabezados globales o secciones complejas que se repiten en varias páginas.

📁 features/ (Interacciones y Casos de Uso del Usuario)
Carpetas aisladas que representan acciones concretas que el usuario puede realizar en la aplicación y que aportan valor de negocio (ej. "EnviarFormulario", "CanjearPuntos", "Autenticacion").

* Cada feature encapsula su propia lógica y se construye utilizando elementos de la capa `entities/`. No representan páginas enteras, sino flujos de acción específicos.

📁 entities/ (Entidades de Negocio)
El núcleo del dominio del proyecto. Contiene la lógica, los modelos y el estado de las entidades de negocio puras (ej. `Usuario`, `Transaccion`, `Recompensa`).

* Cada entidad se divide internamente en Segmentos:

  * `ui/`: Componentes visuales estrictamente ligados a la entidad (ej. una tarjeta que muestra los datos de un usuario).

  * `model/`: Estado, interfaces (antiguo `core/models`) y tipos estrictos de la entidad.

  * `api/`: Servicios de comunicación con el backend (antiguo `core/services`) específicos para esta entidad.

📁 shared/ (Código Reutilizable y Agnóstico)
La capa más baja. Bloques de construcción completamente independientes que no conocen absolutamente nada sobre la lógica transaccional o el negocio del proyecto.

* `ui/`: Componentes base, botones estandarizados, modales genéricos (aquí se integran envoltorios de librerías visuales como Taiga UI).

* `api/`: Configuraciones base para peticiones HTTP (ej. el cliente HTTP genérico).

* `lib/` o `utils/`: Funciones puras, validadores matemáticos y formateadores globales.

**Regla de Oro de la Arquitectura (Para desarrolladores):**
Un módulo en una capa específica solo puede importar módulos de las capas que están por debajo de ella. Por ejemplo, un componente en `features/` puede importar de `entities/` y `shared/`, pero jamás de `pages/` o `app/`. Esto evita dependencias circulares y conflictos en el código.

## 🔌 3. Conexión con la API y Manejo de Estado

### Comunicación HTTP

Toda interacción con el servidor se realiza mediante el cliente HTTP nativo del framework. Está estrictamente prohibido realizar peticiones directas desde los componentes visuales. Las llamadas deben encapsularse en la capa de `core/services/` utilizando los modelos definidos.

### Interceptores y Seguridad

La seguridad en la comunicación se maneja de forma centralizada a través de un interceptor de autenticación (`auth.interceptor.ts`):

* **Inyección de Identidad:** El interceptor recupera automáticamente el token de acceso `[ej. JWT]` desde el almacenamiento local seguro y lo añade en las cabeceras HTTP como un `Bearer Token` para rutas protegidas.

* **Manejo de Errores Comunes:**

  * **Error 401 (No Autorizado):** Si la sesión ha expirado en el servidor, el interceptor limpia el almacenamiento local del cliente, interrumpe el flujo, muestra una alerta al usuario y lo redirige automáticamente a la pantalla de acceso (`/login`).

  * **Error 403 (Prohibido):** Se detecta la falta de privilegios del rol, manteniendo la sesión activa pero desplegando un mensaje de restricción de acceso en la interfaz.

### Manejo de Estado

Para mantener una arquitectura ligera y evitar la sobreingeniería de librerías de estado globales (como NgRx o Redux), el estado y la persistencia de sesión se gestionan mediante servicios inyectables personalizados basados en programación reactiva nativa (`[ej. BehaviorSubject / Signals]`), actuando como almacenes de datos (Stores) ligeros.

## 🎨 4. Guía para la UI y Estilos (Design System)

Con el fin de asegurar la consistencia visual, la accesibilidad de las interfaces y acelerar la velocidad de entrega del equipo, el diseño visual sigue estas reglas institucionales:

* **Ecosistema Visual / UI Kit:** La aplicación utiliza **[Librería de Componentes de la Empresa, ej. Taiga UI / Tailwind CSS / Material]** como base de diseño. Ningún desarrollador debe escribir estilos CSS manuales para layouts, botones o tipografías estándares.

* **Formatos de Formulario:** La manipulación y enmascaramiento de entradas de datos complejas (teléfonos, monedas, fechas) se delega a utilidades globales configuradas en `shared/` para evitar comportamientos inconsistentes en los inputs de texto.

## 🗺️ 5. Mapa de Módulos y Enrutamiento (Routing)

Las rutas de la aplicación están ligadas directamente a la carpeta `features/`. Cada módulo de negocio debe configurarse con **Carga Diferida (*Lazy Loading*)** para optimizar el rendimiento de la aplicación al iniciar.

|Ruta del Navegador  |Módulo de Características  |Tipo de Acceso / Guard  |Propósito del Módulo                                      |
|------------------  |---------------------------|------------------------|----------------------------------------------------------|
|`/login`            |`login/`                   |Público                 |Pantalla de acceso inicial al sistema                     |
|`/dashboard`        |`dashboard/`               |Protegido (`authGuard`) |Panel principal y métricas generales del usuario          |
|`/admin`            |`admin/`                   |Privado (`roleGuard`)   |Herramientas de administración y configuración del sistema|
|`/[nombre_ruta]`    |`[nombre_feature]/`        |[Tipo de Acceso]        |[Explicación concisa de la nueva funcionalidad]           |

*Nota para el equipo: Cada que se agregue una nueva vista al sistema, se debe registrar en esta tabla especificando la protección de seguridad correspondiente.*
