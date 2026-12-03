<div align="center">

# Desafío Cálculo Mental

**Aplicación móvil multiplataforma de entrenamiento aritmético desarrollada con React Native y Expo**

</div>

---

## Descripción

**Desafío Cálculo Mental** es una aplicación interactiva para practicar cálculo aritmético bajo presión de tiempo. Incluye cuatro modos de juego, tres niveles de dificultad progresiva, feedback sonoro y persistencia local de puntajes y estadísticas con gráficos SVG.

---

## Características principales

### Modos de juego
- **Clásico:** ingresás manualmente el resultado de la operación matemática.
- **Verdadero / Falso:** determinás rápidamente si la igualdad mostrada es correcta o incorrecta.
- **Multiple Choice:** elegís la respuesta correcta entre cuatro opciones generadas dinámicamente.
- **Contra Reloj:** respondés operaciones de manera continua hasta cometer un error.

En los modos por rondas se puede configurar la cantidad de preguntas (**5, 10, 15, 20 o 30**).

### Niveles de dificultad

| Nivel | Rango numérico | Operaciones | Tiempo por pregunta | Multiplicador |
| :--- | :---: | :---: | :---: | :---: |
| **Fácil** | 1 – 10 | `+`, `-` | 10 s | x1 |
| **Medio** | 5 – 50 | `+`, `-`, `*` | 8 s | x1.5 |
| **Difícil** | 10 – 100 | `+`, `-`, `*`, `/` *(exactas)* | 6 s | x2 |

### Puntuación, audio y estadísticas
- **Puntaje dinámico:** `100` pts si respondés correctamente dentro del 75% del tiempo disponible, `70` pts si acertás pasado ese umbral, y `-30` pts por respuesta incorrecta, escalado según el multiplicador de dificultad.
- **Feedback sonoro:** reproducción de efectos de acierto y error mediante `expo-av`.
- **Persistencia local (`AsyncStorage`):** almacenamiento del historial de partidas, ranking de los **50 mejores puntajes** y estadísticas globales de precisión desglosadas por modo y dificultad, con gráfico circular personalizado en SVG (`PieChart`).

---

## Stack tecnológico

- **Framework:** React Native `0.81.5` + React `19.1.0` + Expo `~54.0`
- **Navegación:** `@react-navigation/native` y `@react-navigation/native-stack`
- **Persistencia:** `@react-native-async-storage/async-storage`
- **Audio y gráficos:** `expo-av`, `react-native-svg`

---

## Estructura del proyecto

```text
desafio_calculo_mental/
├── App.js                              # Navegación principal (Stack Navigator) y carga de estadísticas
├── app.json                            # Configuración de Expo
├── package.json                        # Dependencias y scripts de ejecución
└── src/
    ├── assets/
    │   └── sounds/                     # Efectos de audio (correcto.mp3, incorrecto.mp3)
    ├── components/
    │   ├── Button.js                   # Botón reutilizable
    │   ├── Cards.js                    # Tarjetas, badges e ítems de estadísticas
    │   ├── PieChart.js                 # Gráfico circular en SVG
    │   ├── Timer.js                    # Temporizador por pregunta
    │   ├── ClassicGameMode.js          # Lógica visual del modo Clásico
    │   ├── TrueFalseGameMode.js        # Lógica visual del modo Verdadero/Falso
    │   ├── MultipleChoiceGameMode.js   # Lógica visual del modo Multiple Choice
    │   └── RaceGameMode.js             # Lógica visual del modo Contra Reloj
    ├── screens/
    │   ├── HomeScreen.js               # Pantalla de inicio y resumen
    │   ├── GameModeScreen.js           # Selector de modo, dificultad y cantidad de preguntas
    │   ├── GameScreen.js               # Pantalla activa de partida
    │   ├── ResultsScreen.js            # Resumen final de la partida
    │   ├── HighScoresScreen.js         # Ranking de mejores puntajes
    │   └── StatisticsScreen.js         # Métricas históricas y gráficos
    ├── services/
    │   ├── gameService.js              # Generación de operaciones, opciones y cálculo de puntaje
    │   ├── storageService.js           # Persistencia de historial, puntajes y estadísticas
    │   └── soundService.js             # Gestión de sonidos con expo-av
    └── styles/
        └── globalStyles.js             # Paleta de colores y estilos compartidos
```

---

## Instalación y ejecución

### Requisitos previos
- **Node.js** (LTS recomendado)
- **Expo Go** en tu dispositivo móvil (para probar en Android/iOS) o un emulador configurado.

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/desafio_calculo_mental.git
cd desafio_calculo_mental

# 2. Instalar dependencias
npm install

# 3. Iniciar el servidor de desarrollo de Expo
npm start
```

También podés lanzar directamente una plataforma específica:

```bash
npm run android   # Abrir en emulador / dispositivo Android
npm run ios       # Abrir en simulador iOS (macOS)
npm run web       # Abrir en navegador web
```
