# 🧪 Guía Técnica de Pruebas Unitarias para el Frontend

**Proyecto:** [Nombre del Proyecto]  
**Tecnologías Base:** [Framework, ej. Angular v18+], [Motor de Ejecución, ej. Jest], [Librería de Interacción, ej. Angular Testing Library], [UI Kit, ej. Tailwind/Taiga UI]

## 1. Arquitectura de Pruebas

El objetivo principal de esta estrategia es garantizar la estabilidad de la interfaz de usuario sin caer en el acoplamiento técnico de la implementación interna. Para ello, se establece un ecosistema conformado por un motor de ejecución rápido aislado y una capa orientada a la simulación del comportamiento del usuario.

### 🧠 Filosofía: Probar el Comportamiento, no la Implementación

* **Caja Negra:** Las pruebas deben interactuar con la interfaz de la misma manera que lo haría un usuario real en producción.
* **Tolerancia ante Refactorizaciones:** Si el desarrollador cambia el nombre de una variable interna, altera la firma de un método privado o modifica la lógica lógica del backend, pero el comportamiento visual final sigue siendo el mismo, la prueba **no debe romperse**.
* **Pruebas Centradas en el Operador:** Para comprobar que el sistema funciona, las pruebas buscan y seleccionan los elementos en la pantalla tal como los identificaría una persona real (por ejemplo, localizando botones por su texto o etiquetas por su descripción semántica), en lugar de acoplarse a selectores de clases CSS o atributos ocultos de código.

## 2. Configuración e Instalación del Entorno

Sigue estos pasos secuenciales para preparar un entorno de ejecución de pruebas optimizado y limpio en el repositorio:

### Paso 2.1: Instalación de Dependencias

Ejecuta el siguiente comando en la terminal para limpiar los paquetes de pruebas por defecto e instalar el motor de pruebas rápido junto con los simuladores de eventos reales:

```bash
npm uninstall karma karma-chrome-launcher karma-coverage karma-jasmine karma-jasmine-html-reporter @types/jasmine jasmine-core
npm install --save-dev jest @types/jest ts-jest @testing-library/angular @testing-library/jest-dom @testing-library/user-event @testing-library/dom jest-environment-jsdom --legacy-peer-deps
```

### Paso 2.2: Configuración del Motor de Pruebas (`jest.config.js`)

Crea o modifica el archivo de configuración del motor de pruebas en la raíz del directorio frontend para mapear las librerías de componentes y activar el reporte de cobertura automatizado:

```javascript
module.exports = {
  preset: 'jest-preset-angular',
  setupFilesAfterEnv: ['<rootDir>/setup-jest.ts'],
  globalSetup: 'jest-preset-angular/global-setup',
  transformIgnorePatterns: ['node_modules/(?!.*\\.mjs$|@[nombre-libreria-ui])'],
  moduleNameMapper: {
    '^@[nombre-libreria-ui]/(.*)$': '<rootDir>/node_modules/@[nombre-libreria-ui]/$1'
  },
  collectCoverage: true,
  coverageReporters: ['html', 'text-summary'],
  coverageDirectory: 'coverage/frontend'
};
```

### Paso 2.3: Configuración del Script de Inicialización (`setup-jest.ts`)

Crea el archivo `setup-jest.ts` en la raíz del proyecto para importar y extender las aserciones semánticas del DOM:

```typescript
import 'jest-preset-angular/setup-jest';
import '@testing-library/jest-dom';
```

### Paso 2.4: Adaptación del Compilador (`tsconfig.spec.json`)

Configura un entorno de compilación aislado para que el tipado reconozca las funciones globales del nuevo motor de pruebas.

1. Localiza o crea el archivo `tsconfig.spec.json` en la raíz del proyecto.

2. Asegúrate de que contenga la siguiente estructura para restringir y aislar el alcance de las pruebas:

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "./out-tsc/spec",
    "types": [
      "jest",
      "node"
    ]
  },
  "include": [
    "src/**/*.spec.ts",
    "src/**/*.d.ts"
  ]
}
```

### Paso 2.5: Integración con las Herramientas de Construcción (`angular.json` o equivalente)

Actualiza la sección de arquitectura de tareas de tu proyecto frontend para delegar la ejecución completa del ciclo de pruebas al nuevo compilador, eliminando configuraciones obsoletas:

```json
{
  "test": {
    "builder": "@angular-devkit/build-angular:jest",
    "options": {
      "tsConfig": "tsconfig.spec.json",
      "polyfills": ["zone.js", "zone.js/testing"]
    }
  }
}
```

## 3. Estándares y Buenas Prácticas de Codificación

Toda prueba escrita en el área de desarrollo debe regirse de manera obligatoria bajo los siguientes lineamientos de diseño de código:

### 3.1 Estructura AAA (Arrange, Act, Assert)

Cada bloque de prueba individual `it()` debe dividirse y organizarse visualmente mediante comentarios estructurados en tres etapas claras:

1. **Arrange (Preparar):** Configurar el estado inicial del caso de uso, instanciar mocks, inyectar datos simulados, renderizar la interfaz y localizar los elementos visuales iniciales.

2. **Act (Actuar):** Desplegar de forma asíncrona la simulación de la acción del usuario (clicks, ingreso de texto, disparadores de navegación).

3. **Assert (Verificar):** Validar de manera estricta que los elementos desplegados en pantalla, las llamadas a servicios de negocio o los cambios de estado coincidan exactamente con el resultado esperado.

### 3.2 Prioridad Estricta de Consultas (Queries)

Se prohíbe el uso de selectores CSS nativos o acoplados a la hoja de estilos (ej. `querySelector('.btn-primary')`). Se deben utilizar las consultas globales de pantalla (`screen`) provistas en el siguiente orden de prioridad semántica:

1. `screen.getByRole(role, { name: /texto_exacto_o_regex/i })` - Para interactuar con botones, enlaces, modales o encabezados.

2. `screen.getByLabelText(/etiqueta_formulario/i)` - Para campos de formulario directamente vinculados a un elemento label corporativo.

3. `screen.getByPlaceholderText(/texto_pista/i)` - Para campos de texto globales sin etiquetas explícitas.

4. `screen.getByText(/mensaje_en_pantalla/i)` - Para validar textos informativos, alertas contextuales, párrafos o notificaciones.

5. `screen.getByTestId('id-especifico')` - Único recurso de escape si el elemento carece por completo de valor semántico o accesibilidad web.

### 3.3 Simulación de Eventos del Navegador

No se permite el uso de disparadores automáticos superficiales (como `fireEvent`). En su lugar, se emplearán motores de simulación humana reales (`userEvent.setup()`), dado que reproducen fielmente todos los sub-eventos nativos del navegador (enfoque de caja de texto, disparadores de teclado, eventos hover y desenfoque).

## 4. Ejemplo Práctico de Componente Estandarizado

A continuación se muestra un arquetipo de suite de pruebas para un componente de interfaz de usuario típico que consume servicios reactivos de negocio e incluye elementos visuales de la librería común:

```typescript
import { render, screen } from '@testing-library/angular';
import { userEvent } from '@testing-library/user-event';
import { [NombreComponente] } from './[nombre-archivo].component';
import { [ModulosUIKitRequeridos] } from '@[libreria-ui]/kit';
import { ReactiveFormsModule } from '@angular/forms';
import { [NombreServicioNegocio] } from '../../services/[nombre-servicio].service';
import { of, throwError } from 'rxjs';

describe('[NombreComponente] - [Nombre del Proyecto]', () => {
  // Función auxiliar de configuración centralizada (Setup)
  async function setup() {
    const mockBusinessService = {
      [metodoClave]: jest.fn()
    };

    const componentObj = await render([NombreComponente], {
      imports: [
        ReactiveFormsModule,
        [ModulosUIKitRequeridos]
      ],
      providers: [
        { provide: [NombreServicioNegocio], useValue: mockBusinessService }
      ]
    });

    return {
      ...componentObj,
      mockBusinessService,
      user: userEvent.setup()
    };
  }

  it('debe mostrar un mensaje de error cuando ocurre una falla en el flujo de negocio', async () => {
    // 1. ARRANGE
    const { mockBusinessService, user } = await setup();
    mockBusinessService.[metodoClave].mockReturnValue(throwError(() => new Error('[Mensaje de Error Simulado]')));

    const inputElement = screen.getByLabelText(/[Texto de la Etiqueta]/i);
    const submitButton = screen.getByRole('button', { name: /[Texto del Botón]/i });

    // 2. ACT
    await user.type(inputElement, '[Valor de Entrada]');
    await user.click(submitButton);

    // 3. ASSERT
    const alertMessage = await screen.findByText(/[Mensaje de Error Simulado]/i);
    expect(alertMessage).toBeInTheDocument();
    expect(mockBusinessService.[metodoClave]).toHaveBeenCalledTimes(1);
  });
});
```

## 5. Flujo de Trabajo: Creación de un Test Paso a Paso

Esta sección dicta el ciclo operativo secuencial obligatorio que todo desarrollador debe seguir para implementar una nueva prueba unitaria desde cero:

### Paso 5.1: Creación del archivo y estructura básica

1. Crea un archivo contiguo al código fuente del elemento bajo evaluación utilizando el sufijo corporativo `.spec.ts` (ej. `mi-modulo.component.spec.ts`).

2. Define el bloque principal de la suite usando la estructura `describe()`, nombrando claramente la entidad o caso de uso.

### Paso 5.2: Configuración del entorno y aislamiento reactivo

1. Dentro del bloque principal, implementa una función `setup()` asíncrona.

2. Invoca el método `render()` de la librería de pruebas pasando el componente correspondiente.

3. Registra las dependencias visuales y módulos de controles web en el arreglo de `imports`.

4. Define los dobles de prueba (Mocks) de los servicios inyectados en la sección de `providers`.

**Políticas de Mocks según el tipo de reactividad:**

* **Flujos de Datos Asíncronos (RxJS):** Si el componente lee datos basados en observables, intercepta la función con `jest.fn().mockReturnValue(of(datosSimulados))`.

* **Estados Reactivos Primitivos (Signals):** Si el componente accede a variables de estado primitivas y reactivas (`Signal<T>`), importa la primitiva nativa del framework en el mock y declárala explícitamente como una señal activa: `miEstado: signal(datosSimulados)`. Omitir esto causará fallas críticas de lectura en la compilación del HTML.

### Paso 5.3: Fase de Preparación (Arrange)

1. Invoca la función `setup()` como primera línea de tu prueba ejecutable `it()`.

2. Identifica, extrae y almacena las referencias de los elementos con los que se simulará la interacción humana mediante los métodos semánticos de `screen`.

3. Inicializa las referencias de control del simulador de usuario (`userEvent.setup()`).

### Paso 5.4: Fase de Ejecución (Act)

1. Ejecuta cada interacción visual de manera secuencial y asíncrona anteponiendo siempre la palabra clave de control `await`.

2. Utiliza `.type(elemento, 'contenido')` para completar cajas de entrada de formularios.

3. Utiliza `.click(elemento)` para disparar eventos de envío o menús contextuales.

### Paso 5.5: Fase de Validación (Assert)

1. Ejecuta las sentencias de validación corporativas `expect()` provistas por el framework de aserciones.

2. Para comprobar la correcta inyección y presencia visual de datos en pantalla, combina el selector semántico con el validador `.toBeInTheDocument()`.

3. Para validar el uso de la infraestructura lógica y de red, inspecciona las funciones espía con los métodos `.toHaveBeenCalled()` o `.toHaveBeenCalledWith()`.

### Paso 5.6: Ejecución y Aseguramiento de Calidad Local

El desarrollador responsable del código está obligado a validar la estabilidad de su entrega ejecutando localmente los comandos integrados en la consola del editor de código antes de enviar un Pull Request:

* Ejecución dirigida y en tiempo real (Modo Observador):

```bash
npm run test -- [nombre_archivo].component.spec.ts --watch
```

* Verificación de la Suite Completa:

```bash
npm run test
```
