## 🧠 Introducción

Este cuaderno tiene como objetivo predecir los resultados de la fase eliminatoria del Mundial 2026 utilizando una **red neuronal** entrenada con datos históricos de partidos internacionales. El modelo estima:

- **Resultado** (local gana, empate, visitante gana).
- **Goles** de cada equipo.
- **Probabilidades** de avance en cada ronda.

A partir de estas predicciones, se simula el torneo completo (octavos, cuartos, semifinales, final y tercer lugar) para obtener **probabilidades de campeón** y de llegar a cada fase.

### 📁 Archivos necesarios

| Archivo | Contenido |
|---------|-----------|
| `datos_historicos.csv` | Partidos históricos con variables detalladas (xG, posesión, remates, etc.). |
| `datos_mundial.csv` | Estadísticas promedio por equipo durante el Mundial 2026. |
| `ranking_fifa.csv` | Puntuación FIFA de cada país (última disponible). |
| `transfermarkt.csv` | Valor de mercado (millones de euros) de cada selección. |
| `partidos.csv` | Calendario completo del torneo (fase de grupos y eliminatoria). |
| `cruces_16avos.csv` | Emparejamientos específicos de la ronda de 16avos. |
| `Grupos_Mundial.csv` | Asignación de equipos a grupos. |
| `detalle_simulacion_torneo.csv` | Simulación previa (para comparación). |

Todos estos archivos deben estar en el entorno de Colab (subidos o en Drive). El código está preparado para ambas opciones.
