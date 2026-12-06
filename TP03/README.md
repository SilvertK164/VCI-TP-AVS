# TP3 – Detección del logo de Coca-Cola con template matching

Visión por Computadora I – Especialización en Inteligencia Artificial (CEIA), FIUBA.

**Integrantes:** Hernando Alexis González, Victoria Villalba Tevez, Silvert Kevin Quispe Pacompia.

Notebook: [`TP3.ipynb`](TP3.ipynb)

## Consigna

Encontrar el logotipo de la gaseosa dentro de las imágenes de `Material_TPs/TP3/images` a partir del template
`Material_TPs/TP3/template`.

1. (4 puntos) Obtener una detección del logo en cada imagen sin falsos positivos.
2. (4 puntos) Plantear y validar un algoritmo para múltiples detecciones en la imagen `coca_multi.png` con el
   mismo template del ítem 1.
3. (2 puntos) Generalizar el algoritmo del ítem 2 para todas las imágenes.

Visualizar los resultados con bounding boxes en cada imagen mostrando el nivel de confianza de la detección.

## Resultados

| Punto | Resultado |
|---|---|
| 1. Una detección por imagen | **6 de 6** imágenes correctas, sin falsos positivos |
| 2. Múltiples detecciones en `coca_multi.png` | **18 de 18** logos, 0 falsos positivos (precision y recall 100%) |
| 3. Mismo algoritmo en todas las imágenes | 24 TP, 0 FP, 1 FN: **precision 100%, recall 96%** |

![Punto 1: una detección por imagen](figuras/punto1_detecciones.png)

![Punto 2: detecciones en coca_multi.png](figuras/punto2_coca_multi.png)

Verde: detección correcta. Gris: logo cortado por el borde (ignorado en la evaluación). Amarillo: logo no
detectado. El número en cada caja es la confianza.

## Método

### Dos problemas del template

- **Margen blanco:** el logo ocupa solo una parte de `pattern.png`, así que se recorta al rectángulo de sus trazos.
- **Polaridad:** en el template el logo es rojo sobre blanco (en grises, oscuro sobre claro), pero en casi todas
  las imágenes es blanco sobre rojo (claro sobre oscuro). Para la correlación normalizada esa inversión da valores
  cercanos a −1, por lo que se usa su **valor absoluto**.

### Detector

1. **Similitud combinada.** En cada posición se calculan dos correlaciones normalizadas (`TM_CCOEFF_NORMED`): sobre
   la intensidad en grises (en valor absoluto) y sobre la magnitud del gradiente (Sobel), que describe la forma de
   los bordes. La confianza es su media geométrica:
   $\text{score} = \sqrt{|r_{\text{int}}| \cdot \max(r_{\text{grad}}, 0)}$.
2. **Escalas y proporción.** El ancho del template se recorre entre el 5% y el 140% del ancho de la imagen
   (60 escalas) y la altura se deforma ±15%. No se usan templates de menos de 60 px de ancho, donde cualquier texto
   alcanza correlaciones similares a las del logo.
3. **Relleno de bordes**, para encontrar logos que salen parcialmente del encuadre.
4. **Máximos locales y NMS** (IoU > 0,3 o caja contenida en otra) para quedarse con una caja por logo.

En el punto 1 se reporta la detección de mayor score de cada imagen. En los puntos 2 y 3 se reportan todas las
detecciones con score ≥ **0,31**, el mismo umbral para todas las imágenes.

### Validación

Se anotaron a mano las cajas de todos los logos: 18 logos completos en `coca_multi.png` (los 3 cortados por el
borde se ignoran), el logo principal de cada imagen individual y un logo pequeño en el vaso de `coca_retro_2.png`.
Con esa referencia se cuentan verdaderos positivos (TP), falsos positivos (FP) y falsos negativos (FN) para cada
umbral.

![Validación del umbral en coca_multi.png](figuras/punto2_umbral.png)

En `coca_multi.png`, cualquier umbral entre 0,25 y 0,36 detecta los 18 logos sin falsos positivos.

![Validación del umbral en todas las imágenes](figuras/punto3_umbral.png)

En todas las imágenes, el rango sin falsos positivos va de 0,29 a 0,33; el umbral 0,31 está en el centro. El único
falso negativo es el logo del vaso de `coca_retro_2.png`, de unos 42 px de ancho, por debajo del tamaño mínimo del
template.

## Comparación con la primera versión del código

Evaluada con la misma referencia, la primera versión del notebook obtenía:

| Punto | Primera versión | Versión final |
|---|---|---|
| 1 | 1 de 6 correctas | 6 de 6 correctas |
| 2 | 1 TP, 25 FP, 17 FN | 18 TP, 0 FP, 0 FN |
| 3 | precision 6%, recall 8% | precision 100%, recall 96% |

Las principales dificultades fueron:

- **Polaridad:** solo se aceptaban correlaciones positivas, así que no se encontraban los logos blancos sobre rojo.
- **Escalas:** había un rango fijo que no alcanzaba para logos grandes, y no se buscaban logos cortados por el borde.
- **Color:** una máscara de rojo generaba cajas sobre tapas y etiquetas en la góndola.
- **Generalización:** el punto 3 aplicaba la detección múltiple solo cuando el archivo se llamaba `coca_multi.png`.
- **Validación:** no se medía si las detecciones eran correctas.

El detalle de cada dificultad y su solución está en el notebook.

## Limitaciones y recomendaciones

- El umbral y el tamaño mínimo se eligieron con estas mismas siete imágenes, y el margen del umbral en el conjunto
  completo es chico (0,29-0,33). Con más imágenes, convendría separar un conjunto para ajustar y otro para medir.
- El template matching no tolera rotaciones grandes ni deformaciones fuertes, y no detecta logos muy pequeños.
  Para eso se podría buscar sobre la imagen ampliada y agregar versiones rotadas del template.
- La confianza es una medida de similitud, no una probabilidad; habría que calibrarla si se necesita una.
- La búsqueda tarda alrededor de un minuto; se puede acelerar reduciendo las imágenes grandes o refinando escalas
  solo alrededor de los mejores candidatos.

Para imágenes más variadas convendría usar descriptores locales (SIFT u ORB con homografía) o un detector entrenado.

## Cómo ejecutarlo

Con el entorno del repositorio instalado (ver el [README principal](../README.md)):

```bash
cd TP03
jupyter nbconvert --to notebook --execute --inplace TP3.ipynb
```

o abrir `TP3.ipynb` en Jupyter / VS Code y ejecutar todas las celdas. La búsqueda de candidatos tarda alrededor de
un minuto.

## Estructura

```
TP03/
├── README.md
├── TP3.ipynb          # notebook con código, salidas y análisis
├── Data/              # copia de Material_TPs/TP3 de la cátedra
│   ├── images/        # 7 imágenes
│   └── template/
│       └── pattern.png
└── figuras/           # figuras exportadas del notebook para este README
```
