# Tic-Tac-Toe - Tutorial React con TypeScript

Este es el juego de Tres en Raya (Tic-Tac-Toe) desarrollado siguiendo el tutorial oficial de React, adaptado a **TypeScript**.

## 🎮 Características

- ✅ Juego funcional de Tic-Tac-Toe para dos jugadores
- ✅ Desarrollado con **React + TypeScript**
- ✅ Turnos alternados entre X y O
- ✅ Detección automática de ganador
- ✅ Historial completo de movimientos
- ✅ Funcionalidad de "viaje en el tiempo" para revisar jugadas anteriores
- ✅ Tipado estricto con TypeScript para mayor seguridad

## 📋 Requisitos previos

Necesitas tener instalado en tu máquina:
- **Node.js** (versión 16 o superior)
- **npm** (viene con Node.js)

Puedes verificar si los tienes instalados ejecutando:
```bash
node --version
npm --version
```

## 🚀 Instalación

1. **Navega a la carpeta del proyecto**
   ```bash
   cd tic-tac-toe-ts
   ```

2. **Instala las dependencias**
   ```bash
   npm install
   ```

## ▶️ Ejecución

Para iniciar el servidor de desarrollo:

```bash
npm start
```

Esto iniciará la aplicación y abrirá automáticamente tu navegador en `http://localhost:3000/`

## 🎯 Cómo jugar

1. El jugador **X** siempre comienza
2. Haz clic en cualquier casilla vacía para hacer tu movimiento
3. Los jugadores alternan turnos automáticamente
4. El primer jugador en conseguir 3 en línea (horizontal, vertical o diagonal) gana
5. Usa los botones del historial a la derecha para volver a jugadas anteriores

## 📁 Estructura del proyecto

```
tic-tac-toe-ts/
├── src/
│   ├── App.tsx         # Componente principal con la lógica del juego
│   ├── App.css         # Estilos específicos del juego
│   ├── index.tsx       # Punto de entrada de la aplicación
│   └── index.css       # Estilos globales
├── public/             # Archivos públicos
├── package.json        # Dependencias y scripts
├── tsconfig.json       # Configuración de TypeScript
└── README.md          # Este archivo
```

## 🛠️ Scripts disponibles

- `npm start` - Inicia el servidor de desarrollo (puerto 3000)
- `npm run build` - Construye la aplicación para producción
- `npm test` - Ejecuta las pruebas
- `npm run eject` - Expone la configuración (no reversible)

## 📚 Conceptos de React aprendidos

Este proyecto cubre los conceptos fundamentales de React:

- **Componentes Funcionales**: Square, Board, Game
- **Props**: Paso de datos entre componentes
- **State (useState)**: Manejo de estado en componentes funcionales
- **Inmutabilidad**: Crear copias de datos en lugar de modificar directamente
- **Lifting State Up**: Mover el estado al componente padre común
- **Keys**: Identificadores únicos para elementos de listas
- **Event Handlers**: Manejo de eventos como clics

## 💻 TypeScript en el proyecto

### Tipos definidos:

```typescript
type SquareValue = 'X' | 'O' | null;

interface SquareProps {
  value: SquareValue;
  onSquareClick: () => void;
}

interface BoardProps {
  xIsNext: boolean;
  squares: SquareValue[];
  onPlay: (nextSquares: SquareValue[]) => void;
}
```

### Ventajas de TypeScript:

- ✅ **Detección temprana de errores**: Errores de tipo antes de ejecutar
- ✅ **Autocompletado mejorado**: IntelliSense en el editor
- ✅ **Refactorización segura**: Cambios con confianza
- ✅ **Documentación integrada**: Los tipos documentan el código
- ✅ **Mejor mantenibilidad**: Código más fácil de entender

## 📖 Tutorial original

Este proyecto está basado en el tutorial oficial de React:
[https://react.dev/learn/tutorial-tic-tac-toe](https://react.dev/learn/tutorial-tic-tac-toe)

Adaptado a TypeScript para la materia de Desarrollo de Aplicaciones Móviles.

## 🎓 Diferencias con JavaScript

### JavaScript (tutorial original):
```javascript
function Square({ value, onSquareClick }) {
  return <button className="square" onClick={onSquareClick}>{value}</button>;
}
```

### TypeScript (este proyecto):
```typescript
interface SquareProps {
  value: SquareValue;
  onSquareClick: () => void;
}

function Square({ value, onSquareClick }: SquareProps) {
  return <button className="square" onClick={onSquareClick}>{value}</button>;
}
```

## 🔧 Tecnologías utilizadas

- **React 18** - Librería de UI
- **TypeScript 4+** - Superset de JavaScript con tipado estático
- **Create React App** - Configuración inicial del proyecto
- **CSS3** - Estilos

## 🎓 Ejercicios adicionales sugeridos

Si quieres seguir practicando, intenta implementar estas mejoras:

1. Para el movimiento actual, mostrar "Estás en el movimiento #..." en lugar de un botón
2. Reescribir el componente `Board` usando dos bucles en lugar de hardcodear los cuadrados
3. Agregar un botón toggle para ordenar los movimientos en orden ascendente o descendente
4. Cuando alguien gane, resaltar las tres casillas que causaron la victoria
5. Cuando no haya ganador, mostrar un mensaje de empate
6. Mostrar la ubicación de cada movimiento en formato (fila, columna)

## 📝 Notas importantes

- Este proyecto usa **Create React App** (no Vite)
- El código está completamente tipado con **TypeScript**
- El servidor de desarrollo se inicia con `npm start` (no `npm run dev`)
- El puerto por defecto es **3000** (no 5173)
