# Apuntes de React y Next.js

## Índice

1. [¿Qué es React?](#1-qué-es-react)
2. [¿Qué es Next.js?](#2-qué-es-nextjs)
3. [Crear un proyecto con Next.js](#3-crear-un-proyecto-con-nextjs)
4. [Estructura de carpetas](#4-estructura-de-carpetas)
5. [Componentes](#5-componentes)
6. [JSX](#6-jsx)
7. [Props](#7-props)
8. [Estado (useState)](#8-estado-usestate)
9. [Efectos (useEffect)](#9-efectos-useeffect)
10. [Enrutamiento con App Router](#10-enrutamiento-con-app-router)
11. [Estilos](#11-estilos)
12. [Conceptos clave a recordar](#12-conceptos-clave-a-recordar)

---

## 1. ¿Qué es React?

**React** es una biblioteca de JavaScript para construir interfaces de usuario. Fue creada por Meta (Facebook) y se basa en el concepto de **componentes**: piezas de UI reutilizables e independientes.

Características principales:
- **Declarativo**: describes cómo debe verse la UI en cada estado, y React se encarga de actualizarla.
- **Basado en componentes**: la UI se divide en piezas pequeñas y reutilizables.
- **Virtual DOM**: React usa una copia virtual del DOM para calcular los cambios mínimos necesarios y actualizar la pantalla de forma eficiente.

---

## 2. ¿Qué es Next.js?

**Next.js** es un framework de React que añade funcionalidades avanzadas sobre React puro:

| Funcionalidad | Descripción |
|---|---|
| **App Router** | Sistema de rutas basado en la estructura de carpetas |
| **Server Components** | Componentes que se renderizan en el servidor (más rápidos) |
| **SSR / SSG** | Renderizado en servidor o generación estática de páginas |
| **API Routes** | Crea endpoints de API dentro del mismo proyecto |
| **Optimización automática** | Imágenes, fuentes, scripts optimizados por defecto |

> Next.js es la forma recomendada de usar React para proyectos reales.

---

## 3. Crear un proyecto con Next.js

### Requisitos previos
- Tener instalado [Node.js](https://nodejs.org) (versión 18 o superior)
- Tener `npm` disponible en la terminal

### Comando de creación

```bash
npx create-next-app@latest
```

### Proceso de instalación (ejemplo real)

```
Need to install the following packages:
  create-next-app@16.1.6
Ok to proceed? (y) y

✔ What is your project named? … my-app
✔ Would you like to use the recommended Next.js defaults? › No, customize settings
✔ Would you like to use TypeScript? … No
✔ Which linter would you like to use? › ESLint
✔ Would you like to use React Compiler? … No
✔ Would you like to use Tailwind CSS? … No
✔ Would you like your code inside a `src/` directory? … No
✔ Would you like to use App Router? (recommended) … Yes
✔ Would you like to customize the import alias (`@/*` by default)? … No

Creating a new Next.js app in /Users/miguel/React/react/my-app.
Using npm.

Installing dependencies:
  - next
  - react
  - react-dom

Installing devDependencies:
  - eslint
  - eslint-config-next
```

### Opciones explicadas

| Opción | Recomendación | Motivo |
|---|---|---|
| TypeScript | No (para empezar) | Añade tipado estático, mejor aprenderlo después |
| ESLint | Sí | Detecta errores en el código automáticamente |
| React Compiler | No (para empezar) | Característica experimental |
| Tailwind CSS | Opcional | Framework de estilos muy popular con React |
| Directorio `src/` | No (para empezar) | Añade una capa extra de carpetas |
| App Router | **Sí** | Es el sistema moderno y recomendado de Next.js |
| Import alias | No (para empezar) | Permite usar `@/` en lugar de rutas relativas largas |

### Arrancar el servidor de desarrollo

```bash
cd my-app
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en el navegador para ver la app.

---

## 4. Estructura de carpetas

Después de crear el proyecto, la estructura base es:

```
my-app/
├── app/                  ← Carpeta principal con las páginas (App Router)
│   ├── layout.js         ← Layout raíz que envuelve todas las páginas
│   ├── page.js           ← Página de inicio (ruta "/")
│   └── globals.css       ← Estilos globales
├── public/               ← Archivos estáticos (imágenes, iconos, etc.)
├── .eslintrc.json        ← Configuración de ESLint
├── next.config.mjs       ← Configuración de Next.js
└── package.json          ← Dependencias y scripts del proyecto
```

---

## 5. Componentes

Un **componente** en React es una función JavaScript que devuelve JSX (HTML dentro de JavaScript).

```jsx
// Componente simple
function Saludo() {
  return <h1>¡Hola, mundo!</h1>;
}

export default Saludo;
```

### Reglas de los componentes

- El nombre del componente **debe empezar en mayúscula** (`Saludo`, no `saludo`).
- Debe devolver **un solo elemento raíz** (se puede usar `<> </>` como contenedor vacío).
- Se exportan con `export default` para usarlos en otros archivos.

### Usar un componente dentro de otro

```jsx
function Tarjeta() {
  return (
    <div>
      <Saludo />
      <p>Bienvenido a mi app.</p>
    </div>
  );
}
```

---

## 6. JSX

**JSX** es la sintaxis que mezcla JavaScript con HTML. Parece HTML, pero tiene algunas diferencias importantes:

| HTML | JSX |
|---|---|
| `class="..."` | `className="..."` |
| `for="..."` | `htmlFor="..."` |
| `<br>` | `<br />` (siempre cierre) |
| `style="color: red"` | `style={{ color: 'red' }}` |

### Expresiones JavaScript en JSX

Usa llaves `{}` para insertar JavaScript dentro del JSX:

```jsx
const nombre = "Miguel";
const edad = 25;

return (
  <div>
    <p>Nombre: {nombre}</p>
    <p>Edad: {edad}</p>
    <p>Año de nacimiento: {2025 - edad}</p>
  </div>
);
```

---

## 7. Props

Las **props** (propiedades) son la forma de pasar datos de un componente padre a un componente hijo.

```jsx
// Definición del componente que recibe props
function Tarjeta({ titulo, descripcion }) {
  return (
    <div>
      <h2>{titulo}</h2>
      <p>{descripcion}</p>
    </div>
  );
}

// Uso del componente pasando props
function App() {
  return (
    <Tarjeta
      titulo="Mi primera tarjeta"
      descripcion="Esta es la descripción de la tarjeta."
    />
  );
}
```

> Las props son de **sólo lectura**: el componente hijo nunca debe modificarlas.

---

## 8. Estado (useState)

El **estado** es información que puede cambiar con el tiempo y que, cuando cambia, hace que React actualice la UI.

```jsx
import { useState } from 'react';

function Contador() {
  // [valorActual, funcionParaCambiar] = useState(valorInicial)
  const [contador, setContador] = useState(0);

  return (
    <div>
      <p>Contador: {contador}</p>
      <button onClick={() => setContador(contador + 1)}>
        Incrementar
      </button>
      <button onClick={() => setContador(0)}>
        Reiniciar
      </button>
    </div>
  );
}
```

### Reglas de useState

- Solo se puede usar dentro de componentes de React.
- No se puede llamar dentro de condicionales o bucles.
- Para actualizar el estado, **siempre usa la función setter** (`setContador`), nunca modifiques la variable directamente.

---

## 9. Efectos (useEffect)

**useEffect** permite ejecutar código cuando el componente se monta, se actualiza o se desmonta. Se usa para operaciones como llamadas a APIs, suscripciones o manipulación del DOM.

```jsx
import { useState, useEffect } from 'react';

function Reloj() {
  const [hora, setHora] = useState(new Date().toLocaleTimeString());

  useEffect(() => {
    // Este código se ejecuta después de renderizar
    const intervalo = setInterval(() => {
      setHora(new Date().toLocaleTimeString());
    }, 1000);

    // Función de limpieza (se ejecuta al desmontar el componente)
    return () => clearInterval(intervalo);
  }, []); // [] = solo se ejecuta una vez al montar

  return <p>Hora actual: {hora}</p>;
}
```

### El array de dependencias

| Valor | Cuándo se ejecuta el efecto |
|---|---|
| Sin array | Cada vez que el componente se renderiza |
| `[]` (vacío) | Solo una vez, al montar el componente |
| `[variable]` | Cada vez que `variable` cambie |

---

## 10. Enrutamiento con App Router

Con el **App Router** de Next.js, las rutas se crean mediante carpetas dentro de `app/`. Cada carpeta con un archivo `page.js` se convierte en una ruta accesible.

```
app/
├── page.js           → ruta "/"
├── about/
│   └── page.js       → ruta "/about"
└── blog/
    ├── page.js       → ruta "/blog"
    └── [id]/
        └── page.js   → ruta "/blog/123" (ruta dinámica)
```

### Ejemplo de página

```jsx
// app/about/page.js
export default function AboutPage() {
  return (
    <main>
      <h1>Sobre mí</h1>
      <p>Esta es la página de información.</p>
    </main>
  );
}
```

### Navegación entre páginas

```jsx
import Link from 'next/link';

function Navbar() {
  return (
    <nav>
      <Link href="/">Inicio</Link>
      <Link href="/about">Sobre mí</Link>
      <Link href="/blog">Blog</Link>
    </nav>
  );
}
```

> Usa siempre el componente `<Link>` de Next.js en lugar de `<a>` para navegar entre páginas internas. Es más rápido porque no recarga la página completa.

---

## 11. Estilos

### CSS Modules (recomendado para componentes)

Crea un archivo `NombreComponente.module.css` junto al componente:

```css
/* Tarjeta.module.css */
.tarjeta {
  border: 1px solid #ccc;
  padding: 16px;
  border-radius: 8px;
}

.titulo {
  font-size: 1.5rem;
  color: #333;
}
```

```jsx
// Tarjeta.js
import styles from './Tarjeta.module.css';

function Tarjeta() {
  return (
    <div className={styles.tarjeta}>
      <h2 className={styles.titulo}>Mi Tarjeta</h2>
    </div>
  );
}
```

### Estilos en línea

```jsx
function Caja() {
  return (
    <div style={{ backgroundColor: 'lightblue', padding: '20px' }}>
      Contenido
    </div>
  );
}
```

---

## 12. Conceptos clave a recordar

| Concepto | Descripción |
|---|---|
| **Componente** | Función que devuelve JSX. Nombre en mayúscula. |
| **JSX** | HTML dentro de JavaScript. Usa `className` en lugar de `class`. |
| **Props** | Datos que pasa el padre al hijo. Solo lectura. |
| **Estado (useState)** | Datos que pueden cambiar. Actualizar con el setter. |
| **Efecto (useEffect)** | Código que se ejecuta después de renderizar. |
| **App Router** | Rutas = carpetas con `page.js` dentro de `app/`. |
| **Link** | Componente de Next.js para navegar sin recargar la página. |
| **`npm run dev`** | Arranca el servidor de desarrollo en `localhost:3000`. |

---

> **Próximos pasos sugeridos:** Explorar `Server Components` vs `Client Components` en Next.js, aprender a hacer llamadas a APIs con `fetch`, y descubrir cómo gestionar formularios en React.