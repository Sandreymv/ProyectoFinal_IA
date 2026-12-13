# Informe ejecutivo: ¿Qué hay en la olla?

**Curso de Inteligencia Artificial**

**Integrantes:**

- Santiago Andrey Morales Valencia - 238053

---

# 1. Los datos: con qué trabajamos

Usamos **todas** las recetas de Food.com: 231.637 recetas y más de 1,1 millones de reseñas. Primero quitamos las que tenían datos imposibles:

| Quitamos la receta si... | Por qué | Recetas |
|:--|:--|--:|
| Tarda 0 minutos | Nada se cocina en 0 minutos: falta el dato | 1.094 |
| Tarda más de 24 horas | Son sobre todo licores y conservas, no una comida para hoy | 2.000 |
| Tiene más de 5.000 calorías por porción | Una persona come unas 2.000 en todo el día | 982 |
| Tiene más de 20 veces el sodio de un día | Nadie puede comerse eso en una porción | 105 |
| No tiene pasos o no tiene nombre | No se puede mostrar en la app | 2 |

Fueron menos de 2 de cada 100, así que casi no perdimos información:

$$
\frac{231.637 - 227.454}{231.637} \times 100 = 1{,}81\,\%
$$

Con las **227.454 recetas** que quedaron vimos que la receta típica tarda 40 minutos y tiene 9 ingredientes y 311 calorías por porción. También vimos que las estrellas ayudan poco a elegir: 76 de cada 100 calificaciones son de 5 estrellas.

# 2. Familias de recetas: cómo organizar la app

**La pregunta:** ¿qué familias de recetas existen y cómo las llamamos en la app?

**La respuesta:** encontramos **6 familias**. Se diferencian sobre todo en qué tan pesada es la receta y en si es dulce o alta en proteína.

| Familia | Recetas | Calorías | Minutos | Ejemplos | Sección en la app |
|:--|--:|--:|--:|:--|:--|
| **Bocados ligeros y rápidos** | 9 % | 64 | 18 | Salsas para untar, pasabocas | Algo rápido y ligero |
| **Dulces ligeros y frutales** | 12 % | 136 | 20 | Batidos, frutas, pudines | Antojo dulce |
| **Clásicos de todos los días** | 25 % | 220 | 37 | Panes, muffins | Lo de siempre |
| **Proteína magra** | 14 % | 292 | 41 | Pollo, carne, albóndigas | Alto en proteína |
| **Postres pesados** | 15 % | 578 | 48 | Tortas y pasteles | Para darse un gusto |
| **Platos fuertes contundentes** | 26 % | 623 | 55 | Guisos, pasteles salados | Comida que llena |

*Calorías por porción y minutos de una receta típica. Los porcentajes están redondeados y por eso suman 101.*

## Cómo las encontramos

Usamos **K-means**, un método que junta las recetas que más se parecen según su nutrición, su tiempo, sus pasos y su número de ingredientes. Nadie le dijo cuáles eran postres.

**Hicimos que todo pesara lo mismo.** Los minutos llegan a 1.440 y los ingredientes solo a 43. Sin un ajuste, el tiempo contaría más solo por tener números más grandes. Por eso acercamos los valores muy altos a los demás (con un logaritmo) y después medimos qué tan lejos está cada dato del promedio:

$$
\text{valor ajustado} = \frac{\text{valor} - \text{promedio}}{\text{variación habitual}}
$$

Un resultado de 0 significa "igual al promedio"; uno positivo, "más"; y uno negativo, "menos".

**Elegimos 6 familias después de probar de 2 a 12.** Con 2 quedan mejor separadas, pero son muy pocas para organizar una app. Entre 4 y 8 la separación es casi igual. Con 6, la familia más pequeña tiene más de 20.000 recetas; con 8 tendría cerca de la mitad.

![Mapa de las 6 familias de recetas](figuras/mapa_grupos.png)

***Figura 1.** Cada punto es una receta. Más a la derecha, más pesada; más arriba, más dulce; más abajo, más proteína.*

## ¿Tienen sentido?

Las comparamos con algo que el método **no** había visto: las etiquetas y las estrellas de los usuarios.

- **Postres: sí coinciden.** El 65 % de los *Postres pesados* tiene la etiqueta de postre, contra el 18 % de todas las recetas.
- **Saludable: solo en parte.** Los *Dulces ligeros y frutales* son los que más llevan esa etiqueta (40 %); *Proteína magra* apenas llega al 13 %. Parece que la gente llama "saludable" a lo frutal y bajo en calorías.
- **Estrellas: ninguna familia gana.** Todas están entre 4,56 y 4,61.

## Qué recomendamos

1. **Usar las 6 familias como secciones de la app**, con los nombres de la tabla.
2. **Ofrecer el tiempo como filtro** ("menos de 30 minutos", "para el fin de semana"), porque no apareció una familia de recetas largas.
3. **Ordenar cada sección por las estrellas de cada receta**, sin presentar una familia como la mejor.
4. **No anunciar los "Dulces ligeros" como saludables:** tienen pocas calorías, pero el 88 % viene del azúcar.

**Para tener en cuenta:** las familias se tocan en los bordes, como muestra la figura. Algunas recetas podrían ir en dos secciones, así que conviene que el equipo pueda moverlas a mano. Además, el método empieza desde puntos al azar; por eso lo repetimos 10 veces y usamos el mejor resultado. Al probar con tres comienzos distintos, las familias salieron casi iguales.
