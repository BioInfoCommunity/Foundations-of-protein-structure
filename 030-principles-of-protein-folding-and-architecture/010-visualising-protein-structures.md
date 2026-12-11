---
layout: default
title: 'Visualizando estructuras de proteínas'
---

# Visualizando estructuras de proteínas

Antes de explorar cómo se organizan las proteínas, es importante que comprendas las herramientas que utilizan los biólogos estructurales para visualizarlas.

Un archivo de estructura de proteína (como un archivo PDB o mmCIF) es esencialmente un archivo de texto grande que contiene las coordenadas X, Y, Z de cada átomo en la proteína. Estas coordenadas se derivan típicamente de experimentos como la cristalografía de rayos X, la criomicroscopía electrónica (cryo-EM) y la resonancia magnética nuclear (NMR), aunque también pueden generarse mediante predicciones computacionales. Además de las coordenadas atómicas, los archivos de estructura contienen metadatos relevantes sobre la “certeza” relativa de las posiciones atómicas.

Sin embargo, una lista de coordenadas atómicas no es intuitiva de interpretar. Para darle sentido a esta información, utilizamos diferentes representaciones gráficas. Cada representación destaca características particulares de la molécula, y la elección de la representación depende de la pregunta que se esté haciendo. Por ejemplo, ¿te interesa la geometría precisa de los enlaces químicos, la forma general de la proteína o cómo podría interactuar con otra molécula? La pregunta que intentes explorar informará la visualización que sea apropiada.

En el extremo más detallado del espectro se encuentran las representaciones **atómicas (o de bolas y palitos)**, que muestran las posiciones individuales precisas de los átomos individuales y sus interacciones covalentes. Sin embargo, un modelo de una proteína entera, con cada átomo mostrado, puede fácilmente volverse visualmente abrumador debido a la gran cantidad de información. A menudo es imposible interpretar la forma general o ver la relación entre partes distantes de la cadena proteica en esta representación.

Para comprender la organización de la proteína, debemos simplificar. Un enfoque común es la **representación de dibujos animados (cartoon)**, que traza el camino del esqueleto polipeptídico y suaviza la mayoría de los detalles atómicos. Esta representación enfatiza patrones recurrentes en el esqueleto que se presentarán en la siguiente sección. Al reducir el desorden visual, se vuelve mucho más fácil ver la arquitectura general y cómo se disponen las diferentes regiones de la cadena entre sí.

En el otro extremo se encuentran las **representaciones de superficie**, que muestran la forma molecular general y proporcionan una vista simplificada basada en las propiedades fisicoquímicas colectivas del aminoácido. Podemos mapear propiedades químicas en esta superficie. Por ejemplo, colorear por potencial electrostático o hidrofobicidad nos permite predecir cómo la proteína interactúa con ligandos u otras proteínas.

Es fundamental recordar que estos modelos macromoleculares no son copias perfectas de la realidad, sino representaciones derivadas de estos datos. Al igual que cualquier modelo, su precisión y fiabilidad pueden variar significativamente. Las estructuras experimentales suelen informar sobre qué tan bien se ajusta el modelo a los datos, mientras que las estructuras predichas (por ejemplo, de AlphaFold) incluyen estimaciones de confianza que pueden ayudarte a decidir qué regiones son probablemente fiables para la inferencia.
