---
layout: default
title: 'El diagrama de Ramachandran: Un mapa de lo posible'
---

# El diagrama de Ramachandran: Un mapa de lo posible

No todas las combinaciones de φ y ψ están permitidas, debido a choques entre los átomos del esqueleto y de las cadenas laterales (es decir, choques estéricos). Las combinaciones permitidas se pueden visualizar utilizando un diagrama de Ramachandran, que mapea los ángulos φ y ψ para los residuos de aminoácidos y es una herramienta clave para comprender y validar las estructuras de proteínas ([Ramachandran, G. N., et al., 1963](https://doi.org/10.1016/S0022-2836(63)80023-6)). Este diagrama revela que los residuos típicamente se agrupan en distintas “islas” correspondientes a estructuras secundarias comunes, como α-hélices y láminas β.

Es importante tener en cuenta que estas regiones ‘permitidas’ varían significativamente para los distintos tipos de aminoácidos. Recuerda que la glicina es el residuo más flexible; debido a que carece de una cadena lateral voluminosa (que contiene solo un átomo de hidrógeno), se enfrenta a menos choques estéricos y puede adoptar ángulos estrictamente prohibidos para otros residuos. En contraste, la prolina es la más restringida. Su cadena lateral forma un anillo cíclico que se une covalentemente al nitrógeno del esqueleto, bloqueando físicamente el ángulo φ y confinando el residuo a un espacio conformacional muy estrecho.

El diagrama de Ramachandran también es una herramienta estándar de validación de estructuras: los residuos que se encuentran lejos de las regiones permitidas pueden indicar problemas de modelado locales, geometría tensa o (raramente) conformaciones genuinamente inusuales que justifican una inspección más cercana.

<div style="max-width: 1000px; margin: 0 auto; text-align: center;">
  <img loading="lazy" decoding="async" src="https://www.ebi.ac.uk/training/online/courses/foundations-protein-structure/wp-content/uploads/sites/311/2026/02/image-26-1024x883.png" 
       alt=""
       width="750"
       height="750"
       style="display: block; margin-left: auto; margin-right: auto;">
</div>
<figcaption style="text-align: center; color: #54585a; margin-top: 0px; margin-left:20px; margin-right:20px; font-size: 16px; margin-block-start: 0.5em !important; margin-block-end: 1.5em !important;">Diagrama de Ramachandran. Este diagrama visualiza el espacio conformacional energéticamente permitido para los residuos de aminoácidos definidos por sus ángulos diedros del esqueleto, φ (phi, eje x) y ψ (psi, eje y). Las regiones coloreadas indican combinaciones angulares que evitan colisiones estéricas entre los átomos del esqueleto y de las cadenas laterales. Las regiones más oscuras representan las conformaciones más favorecidas energéticamente. Las regiones más claras representan conformaciones permitidas (pero menos óptimas energéticamente). El espacio en blanco representa regiones no permitidas donde la obstrucción estérica (choques entre átomos) impide que la cadena proteica adopte esos ángulos. Los cuatro paneles corresponden a diferentes clases de residuos: residuos generales, glicina, prolina y pre-prolina (residues antes y después de la prolina), cada uno exhibiendo preferencias conformacionales distintas debido a las diferencias en la geometría de la cadena lateral y las restricciones estéricas.</figcaption>
