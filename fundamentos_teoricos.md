# Fundamentos teóricos: análisis y predicción del riesgo de incumplimiento crediticio

## 1. Riesgo de incumplimiento

El incumplimiento crediticio ocurre cuando un deudor no realiza los pagos establecidos en las condiciones de una obligación. En este proyecto la variable objetivo indica si el cliente incumplió el pago del siguiente mes. Es una variable binaria: 1 representa incumplimiento y 0 ausencia de incumplimiento.

El modelo estima una probabilidad condicional: la probabilidad de observar incumplimiento dadas las características registradas del cliente. No calcula una certeza ni demuestra por qué una persona incumple.

## 2. Estadística descriptiva

### Media

\[\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i\]

Se suman las observaciones y se divide entre el número de observaciones. La media representa el centro aritmético, pero puede verse afectada por valores extremos.

### Varianza muestral

\[s^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2\]

Cada observación se compara con la media; la diferencia se eleva al cuadrado para que desviaciones positivas y negativas no se cancelen y para dar más peso a diferencias grandes. Se divide entre n-1 como corrección habitual al estimar la varianza poblacional desde una muestra.

### Desviación estándar

\[s=\sqrt{s^2}\]

La raíz cuadrada devuelve la dispersión a las unidades originales de la variable.

### Mediana y cuartiles

La mediana divide las observaciones ordenadas en dos mitades. Los cuartiles dividen la distribución en cuatro segmentos. Son medidas robustas frente a valores extremos comparadas con la media.

## 3. Correlación

La correlación de Pearson mide asociación lineal entre dos variables:

\[r_{XY}=\frac{\operatorname{Cov}(X,Y)}{s_Xs_Y}\]

La covarianza indica si ambas variables tienden a desviarse de sus medias en la misma dirección o en direcciones opuestas. Dividir por sus desviaciones estándar elimina las unidades y acota el coeficiente entre -1 y 1. Correlación no implica causalidad y puede no detectar relaciones no lineales.

## 4. Probabilidad condicional y clasificación

El objetivo predictivo es estimar \[P(Y=1\mid X)\], es decir, la probabilidad de incumplimiento dado el vector de características X. Para producir una etiqueta binaria se compara esa probabilidad con un umbral. El umbral controla el intercambio entre falsos positivos y falsos negativos.

## 5. Regresión logística

La regresión logística forma primero una combinación lineal de predictores:

\[z=\beta_0+\beta_1x_1+\cdots+\beta_px_p\]

La función logística transforma cualquier valor real de z a un valor entre cero y uno:

\[p=\frac{1}{1+e^{-z}}\]

El número e aparece en la función exponencial. La transformación produce probabilidades válidas y tiene forma sigmoide. Cuando z aumenta, p aumenta; cuando z disminuye, p se acerca a cero.

Los *odds* son la razón entre la probabilidad de ocurrencia y la de no ocurrencia:

\[\operatorname{odds}=\frac{p}{1-p}\]

El logaritmo natural de los odds se llama *log-odds* o logit:

\[\log\left(\frac{p}{1-p}\right)=z\]

Por eso la regresión logística es lineal en los log-odds. Un coeficiente positivo aumenta los log-odds estimados, manteniendo fijas las demás variables; no es directamente un cambio constante en la probabilidad.

### Escalamiento

StandardScaler transforma cada variable numérica como \[z_i=(x_i-\mu)/\sigma\]. Se resta la media para centrarla en cero y se divide entre la desviación estándar para expresarla en unidades de desviación estándar. Esto facilita la optimización y hace comparables las escalas de los predictores.

### Pesos de clase

Cuando una clase es menos frecuente, el ajuste puede ponderar más sus errores. `class_weight="balanced"` calcula pesos inversamente proporcionales a la frecuencia de cada clase. No cambia las etiquetas ni añade observaciones.

## 6. Random Forest

Un árbol de decisión divide observaciones mediante reglas sobre las variables. Random Forest entrena múltiples árboles con muestras bootstrap y subconjuntos aleatorios de predictores. La combinación reduce la dependencia de un único árbol y puede capturar relaciones no lineales e interacciones.

La importancia por impureza resume cuánto contribuye una variable a reducir la impureza en las divisiones. No mide causalidad y puede favorecer predictores con muchas divisiones posibles o variables correlacionadas.

## 7. Matriz de confusión

| | Predicho no incumple | Predicho incumple |
|---|---:|---:|
| Real no incumple | Verdadero negativo (VN) | Falso positivo (FP) |
| Real incumple | Falso negativo (FN) | Verdadero positivo (VP) |

Un falso positivo señala riesgo cuando no se observó incumplimiento; un falso negativo no detecta un incumplimiento observado. En un entorno financiero pueden tener costos distintos.

## 8. Métricas de clasificación

### Accuracy

\[Accuracy=\frac{VP+VN}{VP+VN+FP+FN}\]

Fracción total de aciertos. Puede ser engañosa cuando las clases están desbalanceadas.

### Precision

\[Precision=\frac{VP}{VP+FP}\]

Entre los casos clasificados como positivos, qué proporción fue positiva.

### Recall

\[Recall=\frac{VP}{VP+FN}\]

Entre los positivos reales, qué proporción detectó el modelo.

### F1

\[F1=2\frac{Precision\cdot Recall}{Precision+Recall}\]

Es la media armónica de precision y recall. Da un valor bajo si una de las dos métricas es baja.

### ROC-AUC

La curva ROC representa tasa de verdaderos positivos frente a tasa de falsos positivos para distintos umbrales. El área bajo la curva resume la capacidad de ordenamiento: la probabilidad de que un positivo aleatorio reciba una puntuación mayor que un negativo aleatorio, con el tratamiento usual de empates. No determina un umbral operativo.

### Average Precision

Resume la curva Precision-Recall y es útil cuando la clase positiva es minoritaria. Su referencia depende de la prevalencia de positivos.

## 9. Selección del umbral y fuga de información

La probabilidad estimada se convierte en clase comparándola con un umbral c. Si p>=c, se predice incumplimiento. Un umbral menor suele elevar recall y también puede elevar falsos positivos; uno mayor suele reducir positivos señalados.

El umbral se elige con validación y se evalúa después en prueba. Si se eligiera con el conjunto de prueba, la evaluación quedaría sesgada porque el conjunto final habría influido en una decisión del modelo.

Las transformaciones como imputación, escalamiento y codificación se ajustan dentro de pipelines usando solo entrenamiento. Esto evita que estadísticas del conjunto de validación o prueba filtren información al entrenamiento.

## 10. Límites de interpretación

El conjunto es observacional e histórico. Los coeficientes, correlaciones e importancias muestran patrones predictivos dentro de los datos, no relaciones causales. Los resultados no se transfieren automáticamente a otros países, periodos o productos financieros. El uso de atributos demográficos en decisiones crediticias plantea riesgos éticos y legales que requieren evaluación específica.

## Referencias

- Yeh, I.-C. (2009). *Default of Credit Card Clients* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H
- Yeh, I.-C., & Lien, C.-H. (2009). The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients. *Expert Systems with Applications, 36*(2), 2473–2480.
- scikit-learn documentation: https://scikit-learn.org/stable/
