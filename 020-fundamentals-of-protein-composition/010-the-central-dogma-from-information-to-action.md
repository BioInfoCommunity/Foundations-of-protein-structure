---
layout: default
title: 'La dogma central: de la información a la acción'
---

# La dogma central: de la información a la acción

La “dogma central” de la biología molecular describe el flujo direccional de la información dentro de una célula:

ADN
→
ARN
→
Proteína

* El ADN sirve como el almacenamiento a largo plazo de la información genética, codificando las instrucciones necesarias para construir proteínas; contiene los “planos”.
* El ARN actúa como un mensajero transitorio. Durante la transcripción, una secuencia específica de genes codificantes de proteínas se copia en ARN mensajero (ARNm). Esta molécula es menos estable que el ADN, permitiendo a la célula aumentar o disminuir rápidamente la producción de proteínas específicas en respuesta a cambios ambientales.
* Las proteínas son el producto funcional final. Durante la traducción, la maquinaria celular (es decir, el ribosoma) lee la secuencia de ARNm para ensamblar una cadena polipeptídica hecha de aminoácidos.

La cadena polipeptídica no permanece lineal por mucho tiempo. Dependiendo de las propiedades químicas de los aminoácidos en la cadena y su interacción entre sí, la cadena se pliega en una forma tridimensional específica (descrita con más detalle a continuación). La secuencia de aminoácidos determina cómo se pliega la cadena. La estructura plegada luego habilita la función biológica.

En resumen: El ADN codifica ARN. El ARN especifica la secuencia de proteínas. La secuencia determina la estructura. La estructura habilita la función.

¿Por qué estudiar proteínas? Las proteínas sustentan cada aspecto de la actividad biológica.

## **El código genético: Redundancia y robustez**

El ribosoma lee el ARNm en grupos de tres nucleótidos llamados **codones**. Con cuatro bases posibles (A, U, C, G), hay 4<sup>3</sup> = 64 combinaciones posibles de codones, pero solo 20 aminoácidos estándar. Como hay más codones (64) que aminoácidos (20), la mayoría de los aminoácidos están codificados por más de un codón. Esta característica se llama degeneración. Por ejemplo, la Glicina está codificada por los codones GGU, GGC, GGA y GGG. Esta redundancia proporciona una robustez biológica crítica contra mutaciones:

* Si un cambio en el ADN resulta en un codón diferente que sigue especificando el mismo aminoácido (por ejemplo, GGT → GGC), la estructura primaria de la proteína permanece sin cambios. A estos se les suele llamar **“mutaciones silenciosas”**, aunque ocasionalmente pueden influir en la velocidad de la traducción.
* Si el cambio resulta en un aminoácido diferente (una “mutación missense”), puede alterar las propiedades fisicoquímicas de la proteína. Reemplazar un aminoácido pequeño y neutral por uno grande y cargado puede alterar el empaquetamiento interno de la proteína, lo que potencialmente puede llevar a un plegamiento incorrecto o pérdida de función.
* Sin embargo, considera una mutación en el ADN donde una citosina en un codón de arginina (CGA) cambia a una timina (C → T). Esto altera el codón a TGA (STOP), resultando en una terminación prematura que produce una proteína truncada, probablemente no funcional. Tales **mutaciones sin sentido** suelen tener consecuencias graves.

<div style="max-width: 850px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="https://www.ebi.ac.uk/training/online/courses/foundations-protein-structure/wp-content/uploads/sites/311/2026/02/codon-deg-1.png"
       alt=""
       width="700"
       height="700"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">La tabla estándar del código genético del ARN. Esta cuadrícula ilustra el mapeo universal de 64 codones de tripletes de ARNm a los 20 aminoácidos estándar utilizados en la biosíntesis de proteínas. La tabla está organizada por la posición de los nucleótidos dentro del trío: la primera letra (eje izquierdo), la segunda letra (eje superior) y la tercera letra (eje derecho). El codón de inicio (AUG), que codifica para Metionina (Met), está resaltado en rojo, indicando el sitio de inicio de la traducción. Los tres codones de parada (UAA, UAG, UGA) se muestran en negrita; estos señalan la terminación de la cadena polipeptídica.</figcaption>

Esto importa para la biología estructural porque muchos cambios en la secuencia son estructuralmente tolerados (sin gran cambio de plegamiento) pero aún pueden alterar la estabilidad, la unión o la regulación. Ver dónde se encuentra un aminoácido específico en la estructura 3D hace que sea más fácil entender cómo una mutación podría cambiar la estabilidad o la función.

Aunque el código genético es universal, diferentes organismos muestran **sesgo de uso de codones**. Aunque varios codones pueden codificar para el mismo aminoácido, un organismo específico (por ejemplo, *E. coli* versus una célula humana) puede "preferir" uno sobre los otros. Esta preferencia a menudo coincide con la disponibilidad de ARN de transferencia (ARNt), las moléculas que llevan aminoácidos al ribosoma ([Yi Liu, Qian Yang, Fangzhou Zhao, 2021](https://doi.org/10.1146/annurev-biochem-071320-112701)). La optimización de codones puede mejorar dramáticamente los rendimientos de expresión de proteínas.
