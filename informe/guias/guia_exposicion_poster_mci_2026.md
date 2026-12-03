# Guía Rápida de Exposición para las Jornadas MCI 2026 (Sin Tecnicismos)

> **Evento:** Jornadas de Investigación del Magíster en Ciencias de la Ingeniería (UDP)  
> **Sesión:** Informática y Telecomunicaciones — Jueves 3 de diciembre de 2026, 14:00 a 16:00 hrs (Sala de Descanso FIC)  
> **Presentación Interactiva Asociada (16 láminas):** [presentacion_poster_jornadas_mci_2026.html](../presentacion_poster_jornadas_mci_2026.html)  
> **PowerPoint Nativo 16:9 (13 láminas):** [Presentacion_Poster_Jornadas_MCI_2026.pptx](../../poster/Presentacion_Poster_Jornadas_MCI_2026.pptx)  
> **Ejemplo Real de Capa Intermedia (`ResNet-50`):** [ejemplo_capa_intermedia_cnn.png](../../figures/00_Resumen/ejemplo_capa_intermedia_cnn.png)  
> **Afiche Oficial A1:** [Poster_Lucas_Vicuna_MCI_2026_A1.pdf](../../poster/Poster_Lucas_Vicuna_MCI_2026_A1.pdf)

---

## 1. Guion Estructurado con Tus Ideas Fuerza («De Perros y Gatos a Bolsas con Atención»)

### A. Clasificar imágenes de tejidos NO es una tarea trivial *(30 s)*
* **Contraste inmediato:** Etiquetar fotos de **manzanas y peras** o **perros y gatos** es fácil: **un niño de 4 años** lo hace en un segundo porque el objeto ocupa toda la foto. En cambio, **un tejido humano es muchísimo más complejo**: no es simplemente mirar un color «sano o no sano», sino que múltiples características propias del tejido (glándulas, núcleos, bordes celulares, arquitectura) definen la patología.
* **Las 4 dificultades críticas de etiquetar tejidos:**
  1. Las imágenes son **gigantescas** y se tendrían que etiquetar **píxel por píxel**.
  2. **Solo médicos expertos** (anatomopatólogos) pueden etiquetarlas.
  3. Es un trabajo **muy demandante** y requiere horas de labor especializada escasa.
  4. **No hay consenso entre profesionales** en casos difíciles (como demuestra nuestra base *MHIST*, evaluada por 7 patólogos).

### B. Paradigma MIL: Bolsas (*Bags*), Instancias e Interpretabilidad *(25 s)*
* Para evitar el etiquetado por píxel usamos **aprendizaje débilmente supervisado** bajo el **paradigma MIL**, que trabaja con **bolsas (*bags*)** formadas por **instancias**:
  * **Bolsa con patología (+):** Si **al menos una instancia** fue marcada o presenta patología.
  * **Bolsa sana (−):** Solo si **ninguna instancia** está marcada.
* El modelo aprende a clasificar **bolsas completas** usando únicamente el diagnóstico general del paciente, y después nos entrega **interpretabilidad** (saber qué instancia dentro de la bolsa activó la alerta).

### C. Formar bolsas con Características Intermedias (CI) en vez de píxeles *(30 s)*
* **MIL original:** La bolsa contiene **recortes crudos de imagen**, que solo tienen **información local** aislada y colapsan la memoria al ser miles.
* **Nuestra propuesta:** Formamos las instancias en el **espacio de Características Intermedias (CI)**, que **concentran contexto vecinal** de la imagen en una sola pasada.
* **¿Qué son las CI?** Una red neuronal preentrenada es una **máquina muy bien diseñada para extraer características en todos los niveles**, y ya está demostrado (*Zambrano et al., 2022*) que las características de **bajo y medio nivel contienen riquísima información** de texturas y formas celulares ahorrando ~**60 % de cómputo** sin reentrenar.

### D. Las 3 Partes de un Modelo MIL y la Atención con Compuerta *(30 s)*
* Clasificar desde capas intermedias también necesita **focalizar la selección de características** dentro de las **3 partes de todo modelo MIL**:
  1. **Backbone *(lo que nosotros modificamos)*:** Truncado en **capas intermedias** en una sola pasada.
  2. **Agregador *(une las características de cada instancia en un solo vector fijo)*:**
     * *Mean Pooling (promedio):* No sirve porque diluye lesiones pequeñas entre tanto tejido sano.
     * *Max Pooling (máximo):* No sirve porque cualquier mancha o ruido aislado dispara falsas alarmas.
     * **Atención con Compuerta (*Gated Attention* — solución moderna utilizada):** Elige cuál es la **información interesante** de las capas intermedias, la **separa de la información irrelevante** y ahorra cómputo (aumentando la velocidad).
  3. **Clasificador *(red neuronal final)*:** Recibe ese único vector fijo limpio y entrega el diagnóstico.

### E. Cinco Bases Médicas Preparadas y Plan a Seminario II *(20 s)*
* Ya auditamos **31,4 GB en 5 bases médicas reales** (*BreaKHis* con 81 pacientes sin fuga de datos, *PCam*, *NCT-CRC*, *MHIST* con 7 patólogos y *CAMELYON16* con 25.235 máscaras para validar la interpretabilidad), dejando todo listo para entrenar y comparar en **Seminario II (julio 2027)**.

---

## 2. Diccionario «Con Peras y Manzanas» (Respuestas de 10 Segundos)

| Término | Explicación rápida y sin fórmulas |
| :--- | :--- |
| **¿Por qué no es como perros y gatos?** | Porque un tejido no tiene una silueta obvia: exige leer arquitectura microscópica en imágenes gigantes donde ni siquiera 7 especialistas siempre coinciden. |
| **Bolsa e Instancias (MIL)** | Como un **cajón de manzanas**: el cajón es la *bolsa* y cada fruta es una *instancia*. Basta 1 manzana mala para rechazar el cajón; es sano solo si ninguna está mala. |
| **Características Intermedias (CI)** | El punto medio (~33 %) de una red preentrenada: ya unió bordes finos con **contexto de los vecinos**, sin llegar a las capas finales pesadas que buscan objetos cotidianos. |
| **Las 3 partes de MIL** | **1) Backbone** (extrae rasgos intermedios), **2) Agregador** (resume todas las instancias en 1 solo vector fijo con atención) y **3) Clasificador** (red final que decide). |
| **Atención con Compuerta (*Gated*)** | Dos filtros en equipo que eligen qué información de las capas intermedias es interesante y bloquean el fondo irrelevante, dando rapidez e interpretabilidad. |

---

## 3. Respuestas Cortas para Preguntas Clave del Jurado

1. **«¿Por qué pusiste un tope de 24 GB en el gráfico de memoria?»**  
   Porque 24 GB es la memoria de una tarjeta gráfica profesional tope de línea de estación de trabajo (como una RTX 4090). Muestra que cortar más de ~4.500 parches a la vez desborda hasta hardware caro, mientras nuestra pasada intermedia usa menos de 3 GB.
2. **«¿Cómo luce realmente esa capa intermedia de la que hablas?»**  
   *(Puedes mostrar la lámina 7 de la presentación o [ejemplo_capa_intermedia_cnn.png](../../figures/00_Resumen/ejemplo_capa_intermedia_cnn.png)):* En `ResNet-50`, las primeras capas ven contornos sueltos, pero al ~33 % el mapa enciende nidos celulares completos con el contexto de sus vecinos en una cuadrícula limpia donde cada celda es una instancia de nuestra bolsa.
3. **«¿Cómo comprobarán la interpretabilidad del modelo?»**  
   Siguiendo la advertencia de *Keshvarikhojasteh et al. (2025)*, reservamos **25.235 máscaras reales** en *CAMELYON16* exclusivamente para la etapa de prueba, midiendo si las zonas que encendió la atención coinciden con la lesión real marcada por patólogos.
4. **«¿Por qué separaron 81 pacientes en vez de mezclar fotos al azar?»**  
   Porque dos muestras del mismo paciente comparten tinción y biología individual; mezclarlas entre entrenamiento y prueba infla artificialmente los resultados (*data leakage*). Separar por paciente garantiza validez clínica ante un paciente nuevo.
