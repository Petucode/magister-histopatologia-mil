# Guía Rápida de Exposición para las Jornadas MCI 2026 (Sin Tecnicismos)

> **Evento:** Jornadas de Investigación del Magíster en Ciencias de la Ingeniería (UDP)  
> **Sesión:** Informática y Telecomunicaciones — Jueves 3 de diciembre de 2026, 14:00 a 16:00 hrs (Sala de Descanso FIC)  
> **Presentación Interactiva Asociada:** [presentacion_poster_jornadas_mci_2026.html](../presentacion_poster_jornadas_mci_2026.html)  
> **Afiche Oficial A1:** [Poster_Lucas_Vicuna_MCI_2026_A1.pdf](../../poster/Poster_Lucas_Vicuna_MCI_2026_A1.pdf)

---

## 1. Tu «Pitch de 2 Minutos» Frente al Póster Impreso

Cuando un profesor de otra mención (Industrias u Obras Civiles) o un compañero se detenga frente a tu póster y te pregunte **«¿De qué trata tu investigación?»**, usa este recorrido en 4 pasos señalando tu afiche con la mano:

1. **El Problema y qué es MIL *(señala arriba a la izquierda — 25 s)*:**  
   *«Cuando digitalizamos una biopsia al microscopio, la imagen tiene millones de píxeles, pero el médico en el hospital solo anota el diagnóstico general del paciente ("sano" o "con patología"), sin tiempo para dibujar célula por célula. Eso es **aprendizaje débilmente supervisado**. Para abordarlo usamos **Aprendizaje Multi-Instancia (MIL)**, que trata toda la biopsia como una "bolsa" donde basta una zona enferma para alertar. El problema es que hoy suelen partir cada biopsia en miles de recortes de píxeles, y eso colapsa incluso tarjetas gráficas grandes de 24 GB.»*
2. **Nuestra Propuesta: Características Intermedias + Atención *(señala al centro a la izquierda — 35 s)*:**  
   *«En vez de cortar miles de pedacitos de píxeles, nuestra idea —inspirada en un trabajo previo del profesor Zambrano— es pasar la imagen **en una sola pasada rápida** hasta las **capas iniciales o intermedias** de una red ya entrenada. Esas capas captan texturas celulares finas, conservan información de lo que hay alrededor para formar la bolsa y ahorran cerca de un 60 % de cálculo. Luego conectamos un **doble filtro de atención (Gated Attention)** que apaga el tejido sano e ilumina en un mapa dónde está el foco sospechoso.»*
3. **Las 5 Bases Médicas que Preparamos *(señala el gráfico de barras a la derecha — 25 s)*:**  
   *«Durante este semestre en Seminario I armamos el diseño y revisamos **31,4 GB en cinco bases médicas reales** de distintos tejidos y escalas: desde muestras acotadas de mama (**BreaKHis**) y ganglio (**PCam**), pasando por colon (**NCT-CRC** y **MHIST** con 7 patólogos), hasta láminas hospitalarias gigantes (**CAMELYON16**). Además cuidamos separar estrictamente a los **81 pacientes únicos** para nunca mezclar muestras de la misma persona entre entrenamiento y prueba.»*
4. **Plan a Seminario II y Cierre *(señala la línea de tiempo abajo — 15 s)*:**  
   *«El próximo semestre en Seminario II implementaremos el modelo completo para medir cuánta memoria y tiempo ahorramos frente al método clásico por recortes manteniendo la precisión diagnóstica.»*

---

## 2. Diccionario «Con Peras y Manzanas» (Por si te preguntan un concepto)

| Término del Póster | Cómo explicarlo en 10 segundos sin fórmulas |
| :--- | :--- |
| **Aprendizaje Débilmente Supervisado** | Aprender usando solo el diagnóstico final de la ficha del paciente (*sano / enfermo*), sin necesitar que un médico dibuje dónde está cada célula mala. |
| **Bolsa e Instancias (MIL)** | Como un **cajón de exportación lleno de manzanas**: el cajón es la *bolsa* (el paciente) y cada manzana adentro es una *instancia* (una zona del tejido). Si hay aunque sea una manzana mala, se rechaza el cajón. |
| **Por qué falla el Promedio** | Si echas **1 gota de tinta roja en un jarro de agua**, al revolver queda casi transparente: promediar esconde los tumores pequeños entre tanto tejido sano. |
| **Gated Attention (Doble Filtro)** | Dos inspectores trabajando juntos: el primero detecta cualquier mancha llamativa y el segundo actúa como una llave de paso que cierra la puerta a las falsas alarmas (manchas de tinta o tejido sano inflamado) y deja pasar solo el foco real, pintando un **mapa de calor**. |
| **Características Intermedias** | Las primeras capas de una red neuronal ven bordes, granos y texturas microscópicas (no objetos grandes) y ya miraron a los píxeles vecinos. Al detener la red ahí en una sola pasada ahorramos ~60 % de cómputo y formamos mejores bolsas que con píxeles sueltos. |

---

## 3. Respuestas Cortas para las Preguntas Más Probables del Jurado

1. **«¿Por qué pusiste un límite de 24 GB en el gráfico de memoria?»**  
   Porque 24 GB es la memoria de video de una tarjeta gráfica tope de línea de escritorio (como una RTX 4090; un computador normal tiene 8 a 16 GB). Muestra que incluso con hardware caro, procesar más de ~4.500 recortes a la vez desborda la memoria, mientras nuestra propuesta ocupa menos de 3 GB.
2. **«¿Por qué no entrenan toda la red neuronal desde cero?»**  
   Porque en medicina las muestras por hospital suelen ser pocas (por ejemplo, 81 pacientes en BreaKHis) y entrenar millones de parámetros desde cero sobreajusta rápido y consume mucha energía. Las primeras capas preentrenadas ya actúan como detectores universales de texturas sin necesidad de reentrenarlas (*Zambrano et al., 2022*).
3. **«¿Cómo sabrán que el filtro de atención está mirando el tumor real y no acertando por casualidad?»**  
   Justamente por un artículo muy reciente (*Keshvarikhojasteh et al., 2025*) que advierte ese riesgo. Por eso rescatamos **25.235 máscaras reales** en *CAMELYON16*: solo en la etapa de prueba compararemos nuestro mapa de atención contra el dibujo médico real para verificar que coincidan.
4. **«¿Por qué es tan importante eso de los 81 pacientes sin mezclar datos?»**  
   Porque dos fotos del mismo paciente comparten exactamente el mismo tinte, corte y biología personal. Si una queda en entrenamiento y otra en prueba, el modelo parece tener 98 % de éxito pero en realidad memorizó al paciente (*data leakage*). Separar por paciente garantiza que el modelo funcione cuando llegue un paciente nuevo.
