# ¿Qué hay en la olla?

Proyecto final de Inteligencia Artificial. Analiza ~230.000 recetas de Food.com con tres técnicas:
árboles de decisión (clasificador de postres), K-means (familias de recetas) y reglas de asociación
(recomendador de ingredientes).

## Integrantes
- Santiago Andrey Morales Valencia - 238053
- Valentina Betancourt Caicedo - 202459411
- Dilan Joseph Sanchez Silva - 2380492

## Contenido
- `proyecto_olla.ipynb`: notebook con las partes 0, 1, 2 y 3
- `Informe_Que_hay_en_la_olla.docx`: informe ejecutivo para el equipo de producto
- `requirements.txt`: versiones fijas de las librerías

## Cómo correrlo
1. Crear el entorno e instalar: `python -m venv .venv`, activarlo y `pip install -r requirements.txt`
2. Descargar `RAW_recipes.csv` y `RAW_interactions.csv` de
   [Kaggle](https://www.kaggle.com/datasets/shuyangli94/food-com-recipes-and-user-interactions)
   y ponerlos en `data/` (no se suben al repo)
3. Abrir el notebook y usar Restart + Run All (tarda unos minutos; semilla fija 2026)