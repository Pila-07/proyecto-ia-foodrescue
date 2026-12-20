# Bitácora del proyecto · Alejando Pila Solano
Una página por hito como máximo. Escríbela mientras trabajas, no el último día.

## Hito 1 · RA3 · Modelo de machine learning

### Decisiones
| Fecha | Qué decidí | Por qué |
|---|---|---|
| 18-12-2026 | Elijo el dataset `food_recipes.csv` | Es el dataset del proyecto con duración total de recetas y variables estructurales y textuales |
| 18-12-2026 | Predigo el tiempo total en minutos (regresión) | El objetivo es estimar una variable continua (`total_min`) |
| 19-12-2026 | Uso MAE como métrica principal (junto a RMSE y R²) | Refleja el error medio en minutos y permite comparar con el baseline sin ocultar los extremos |
| 20-12-2026 | Me quedo con el pipeline `HistGBR` exportado en `modelos/histgbr_total_min.joblib` | Encapsula preprocesado y predicción con 0.000000 min de diferencia al recargar (155,0 KB) |

### Qué probé y qué salió
- Probé `DummyRegressor` como referencia y salió **MAE 30,55 min** (RMSE **109,43 min**, R² **-0,036**).
- Probé `HistGBR` ajustado (`max_depth=4`, `learning_rate=0.05`, categóricas `<= 50`) y salió **MAE 35,44 min** en *test* (RMSE **105,76 min**, R² **0,032**), error máximo **2.801,69 min** (fila `2485`, 9,15 % > 60 min) y **36,9 min** en una receta nueva de prueba.
- Probé `K-Means` (`k=4`) en agrupamiento y detecté un extremo aislado en el Grupo 2 (**7.210,0 min**).

### Problemas y cómo los resolví
- El modelo ajustado empeora el MAE frente al *dummy* y subestima recetas muy largas por ruido, *outliers* y falta de tiempos pasivos; lo documenté en conclusiones y dejé previstas mejoras (limpiar extremos, transformación logarítmica y señales de texto).
- Al ejecutar *Restart & Run All*, el bloque de entrenamiento/preprocesado tardó en avanzar; esperé a que terminara sin errores y guardé con `Ctrl+S`.

### Uso de IA
| Para qué la usé | Qué herramienta | Qué tuve que cambiar o entender yo |
|---|---|---|
| Revisar estructura de secciones 9–10 y checklist final | Gemini | Verificar variables reales del cuaderno, comprobar la salida de 36,9 min y ejecutar *Restart & Run All* |

## Hito 2 · RA4
*(se rellena en enero)*

## Hito 3 · RA5
*(se rellena en febrero)*