---
layout: default
title: 'Visualizando estructuras de proteínas'
---

# Visualizando estructuras de proteínas

Antes de explorar cómo están organizadas las proteínas, es importante entender las herramientas que los biólogos estructurales utilizan para visualizarlas.

Un archivo de estructura de proteína (como un archivo PDB o mmCIF) es esencialmente un gran archivo de texto que contiene las coordenadas X, Y, Z para cada átomo en la proteína. Estas coordenadas suelen derivarse de experimentos como la cristalografía de rayos X, la criomicroscopia electrónica (cryo-EM) y la resonancia magnética nuclear (RMN), aunque también pueden generarse mediante predicciones computacionales. Además de las coordenadas atómicas, los archivos de estructura contienen metadatos relevantes sobre la "certeza" relativa de las posiciones atómicas.

Sin embargo, una lista de coordenadas atómicas no es intuitiva de interpretar. Para dar sentido a esta información, utilizamos diferentes representaciones gráficas. Cada representación destaca características particulares de la molécula, y la elección de la representación depende de la pregunta que se esté haciendo. Por ejemplo, ¿estás interesado en la geometría precisa de los enlaces químicos, la forma general de la proteína o cómo podría interactuar con otra molécula? La pregunta que estás tratando de explorar informará la visualización que es apropiada.

En el extremo más detallado del espectro están las representaciones **atómicas (o de bola y palo)**, que muestran las posiciones individuales precisas de los átomos individuales y sus interacciones covalentes. Sin embargo, un modelo de una proteína completa, con cada átomo mostrado, puede volverse visualmente abrumador debido a la gran cantidad de información. A menudo es imposible interpretar la forma general o ver la relación entre partes distantes de la cadena de la proteína en esta representación.

Para entender la organización de la proteína, debemos simplificar. Un enfoque común es la **representación de dibujos animados**, que traza el camino del esqueleto del polipéptido y suaviza la mayoría de los detalles atómicos. Esta representación enfatiza los patrones recurrentes en el esqueleto que se introducirán en la siguiente sección. Al reducir el desorden visual, se vuelve mucho más fácil ver la arquitectura general y cómo diferentes regiones de la cadena están dispuestas en relación entre sí.

En el otro extremo están las **representaciones de superficie**, que muestran la forma molecular general y proporcionan una vista simplificada basada en las propiedades fisicoquímicas colectivas del aminoácido. Podemos mapear propiedades químicas en esta superficie. Por ejemplo, colorear por potencial electrostático o hidrofobicidad nos permite predecir cómo la proteína interactúa con ligandos u otras proteínas.

Es crucial recordar que estos modelos macromoleculares no son copias perfectas de la realidad, sino representaciones derivadas de estos datos. Al igual que cualquier modelo, su precisión y confiabilidad pueden variar significativamente. Las estructuras experimentales suelen informar sobre qué tan bien se ajusta el modelo a los datos, mientras que las estructuras predichas (por ejemplo, de AlphaFold) incluyen estimaciones de confianza que pueden ayudarte a decidir qué regiones son probablemente confiables para la inferencia.
