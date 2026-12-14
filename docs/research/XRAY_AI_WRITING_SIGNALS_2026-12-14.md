# Investigación X-Ray — Huellas de escritura generada por inteligencia artificial

**Fecha de corte:** 2026-12-14  
**Versión:** 1.0, informe de exploración bibliográfica  
**Estado:** RESEARCH / NO VALIDADO PARA PRODUCCIÓN  
**Alcance:** español e inglés, lingüística, estilometría, señales computacionales, procedencia y robustez.  
**Base de la rama:** b0022cebc2280cfb87019e8d6ada96c863a8833b.

## 1. Resumen ejecutivo y metodología

Este informe conserva el contenido de la investigación X-Ray realizada en la conversación del 14 de diciembre de 2026: 150 candidatos, 23 entradas bibliográficas principales, 13 repositorios, 7 entradas de datos/corpus, tres guías y una fuente de marcas de agua. Hay solapamientos entre entradas; no son 47 fuentes independientes. Se cruzaron publicaciones científicas, catálogos editoriales, universidades, repositorios y corpus. Se distinguieron observaciones, evidencia experimental de familias e hipótesis. No se encontró una herramienta autónoma denominada X-Ray; se utilizó búsqueda web cruzada. No es una revisión sistemática PRISMA ni un metaanálisis. No hay registro exportado completo de consultas, ni se verificaron nuevamente todos los enlaces durante la publicación de este informe. Algunos resultados de la búsqueda inicial se consultaron por resumen; el recurso OSF no permitió acceso directo. Las referencias reproducen los enlaces de aquella búsqueda y algunos títulos son etiquetas abreviadas, no citas bibliográficas normalizadas.

**Tesis:** ninguna palabra, raya, error o construcción por sí sola demuestra autoría IA. Las distribuciones se solapan y dependen del idioma, modelo, fecha, género, longitud, instrucciones y edición. El objetivo es identificar evidencia reproducible, no decidir si un texto simplemente suena artificial.

### Resultados destacados de la búsqueda inicial (reportados por las fuentes, no reproducidos por XRay)

| Fuente | Hallazgo reportado | Limitación |
|---|---|---|
| S01 | 284 rasgos, 30 modelos, 10 dominios; riqueza léxica destacada en inglés. | No extrapolar automáticamente a español ni a todos los LLM. |
| S02 | 630 textos, 15 rasgos, 6 generadores; F1 reportado 0,943; longitud de oración destacada. Publicación indicada: 25-11-2026. | F1 condicionado al corpus, partición y configuración; no equivale a exactitud universal. |
| S15 | Aproximadamente 15 millones de resúmenes científicos analizados; cambios anormales de frecuencia léxica tras popularización de LLM. | Señal agregada de población, no prueba de autoría individual. |
| D02 | MULTITuDE: 74.081 textos, 8 modelos, 11 idiomas. | Revisar dominios, licencia y versiones. |
| S19 | 636 referencias bibliográficas generadas; 55% inventadas en GPT-3.5 y 18% en GPT-4 en el experimento publicado en 2023. | No extrapolar tasas a modelos posteriores ni tratar una cita falsa como prueba de IA. |

Los estudios pueden divergir en la dirección de riqueza léxica, longitud de oración y otros rasgos. No asumir que todas las IA presentan baja diversidad o baja perplejidad.

## 2. Taxonomía maestra de 150 patrones

**E:** familia estudiada cuantitativa o experimentalmente; la dirección, utilidad y respaldo de cada candidato requieren comprobación. **O:** observación/editorial o ejemplo ilustrativo. **H:** hipótesis de investigación. **T:** rastro de trazabilidad, cuya autenticidad debe verificarse. Estas categorías no son etiquetas de clasificación ni probabilidades; tampoco acreditan validación de cada rasgo por separado.

### A. Léxico y selección de palabras

Referencias orientativas de la familia: S01,S05,S06,S11,S14,S15,S17. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P001 | Concentración excesiva de palabras favoritas de un modelo. | E |
| P002 | Vocabulario académico inusualmente frecuente. | E |
| P003 | Preferencia por abstracciones frente a descripciones concretas. | E |
| P004 | Distribución atípica de palabras frecuentes. | E |
| P005 | Diversidad léxica distinta de un corpus humano equivalente. | E |
| P006 | Repetición de combinaciones de palabras. | E |
| P007 | Densidad léxica anómala para el género. | E |
| P008 | Sinónimos poco naturales en contexto. | O |
| P009 | Terminología sofisticada para asuntos sencillos. | O |
| P010 | Frecuencia atípica de palabras funcionales. | E |
| P011 | Vocabulario formal en situaciones informales. | E |
| P012 | Adjetivación ornamental sin información adicional. | O |
| P013 | Expresiones prefabricadas recurrentes. | O |
| P014 | Escasez de modismos regionales espontáneos. | H |
| P015 | Vocabulario genérico intercambiable entre temas. | O |

### B. Frases hechas y muletillas (ejemplos españoles, no validados individualmente)

Referencias orientativas de la familia: S15,G01,G02,G03. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P016 | Es importante destacar que… | O |
| P017 | Cabe señalar que… | O |
| P018 | En el contexto actual… | O |
| P019 | En un mundo cada vez más… | O |
| P020 | Desde una perspectiva integral… | O |
| P021 | Desempeña un papel fundamental… | O |
| P022 | Representa un cambio de paradigma… | O |
| P023 | Es un claro reflejo de… | O |
| P024 | A lo largo de la historia… | O |
| P025 | En constante evolución… | O |
| P026 | Un amplio abanico de posibilidades… | O |
| P027 | Un enfoque holístico… | O |
| P028 | Resulta crucial comprender… | O |
| P029 | En última instancia… | O |
| P030 | Vale la pena mencionar… | O |

### C. Sintaxis y gramática

Referencias orientativas de la familia: S07,S08,S10,S11,S17,G03. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P031 | Repetición de plantillas sintácticas. | E |
| P032 | Variabilidad reducida de estructuras oracionales. | E |
| P033 | Frecuencia atípica de sustantivos. | E |
| P034 | Frecuencia atípica de adjetivos. | E |
| P035 | Frecuencia atípica de adverbios. | E |
| P036 | Distribución particular de pronombres. | E |
| P037 | Distribución particular de auxiliares. | E |
| P038 | Diferencias en el uso de voz pasiva. | E |
| P039 | Abundancia de nominalizaciones. | E |
| P040 | Construcciones participiales recurrentes. | E |
| P041 | Frecuencia anómala de subordinadas. | E |
| P042 | Profundidad atípica del árbol sintáctico. | E |
| P043 | Distancias anómalas de dependencias gramaticales. | E |
| P044 | Preferencia por determinadas categorías gramaticales. | E |
| P045 | Menor adaptación sintáctica al registro. | E |

### D. Retórica

Referencias orientativas de la familia: G01,G02,G03,S10. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P046 | Contraposición negativa: No es X, es Y. | O |
| P047 | Ampliación enfática: No solo X, sino también Y. | O |
| P048 | Contraste correctivo: Más que X, se trata de Y. | O |
| P049 | Enumeraciones de tres elementos: rapidez, seguridad y eficiencia. | O |
| P050 | Paralelismo: Crear para aprender. Aprender para crecer. | O |
| P051 | Falsa dicotomía: No se trata de tecnología, sino de personas. | O |
| P052 | Pregunta retórica seguida de respuesta: ¿La solución? Un nuevo enfoque. | O |
| P053 | Afirmación y reformulación enfática: Esto transforma el proceso. Lo cambia por completo. | O |
| P054 | Contraste simétrico: Menos esfuerzo, más resultados. | O |
| P055 | Concesión prefabricada: Si bien presenta desafíos, ofrece oportunidades. | O |
| P056 | Metáforas convencionales: tender puentes, abrir puertas, sembrar ideas. | O |
| P057 | Acumulación de calificativos: innovador, dinámico, transformador. | O |
| P058 | Motivación genérica: Cada desafío es una oportunidad. | O |
| P059 | Afirmación categórica sin justificación: Este es el verdadero secreto del éxito. | O |
| P060 | Moraleja intercambiable: El cambio comienza con nosotros. | O |

### E. Puntuación, tipografía y formato

Referencias orientativas de la familia: S02,G01,G02,G03. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P061 | Uso reiterado de raya larga (—); señal histórica no universal. | O |
| P062 | Dos puntos recurrentes para introducir explicaciones. | O |
| P063 | Distribución particular de comas. | E |
| P064 | Frecuencia atípica de signos de puntuación. | E |
| P065 | Abuso de negritas. | O |
| P066 | Listas con encabezados en negrita y dos puntos. | O |
| P067 | Capitalización de títulos impropia del español. | O |
| P068 | Markdown residual. | O |
| P069 | Separadores horizontales mecánicos. | H |
| P070 | Emojis como indicadores de secciones. | O |
| P071 | Presentación visual excesivamente uniforme. | H |
| P072 | Cambios de sistema de comillas. | H |
| P073 | Numeraciones y viñetas innecesarias. | O |
| P074 | Tablas excesivas respecto del contenido. | H |
| P075 | Residuos de sintaxis conversacional. | O |

### F. Ritmo y párrafos

Referencias orientativas de la familia: S01,S02,S07,S10,S14. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P076 | Baja variabilidad de longitud oracional. | E |
| P077 | Longitud media de oración atípica. | E |
| P078 | Distribución anómala de oraciones cortas y largas. | E |
| P079 | Variación reducida del ritmo narrativo. | H |
| P080 | Párrafos de dimensiones similares. | H |
| P081 | Transiciones demasiado regulares. | O |
| P082 | Patrón repetitivo afirmación-explicación-cierre. | O |
| P083 | Introducción que anuncia exactamente lo que se explicará. | O |
| P084 | Conclusiones que repiten la introducción. | O |
| P085 | Recapitulaciones innecesarias en cada apartado. | O |
| P086 | Estructura mecánica de ventajas y desventajas. | O |
| P087 | Equilibrio artificial entre argumentos de importancia desigual. | H |
| P088 | Distribución demasiado regular de ejemplos. | H |
| P089 | Segmentación excesiva de conceptos simples. | H |
| P090 | Escasa adaptación estructural al género. | E |

### G. Semántica y argumentación

Referencias orientativas de la familia: S08,S11,S17,G01. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P091 | Muchas palabras con escasa información nueva. | O |
| P092 | Repetición de ideas mediante reformulaciones. | E |
| P093 | Explicaciones aparentemente profundas pero superficiales. | O |
| P094 | Importancia desproporcionada de hechos menores. | O |
| P095 | Generalizaciones sin evidencia concreta. | O |
| P096 | Relaciones causales no demostradas. | H |
| P097 | Argumentos intercambiables entre temas. | O |
| P098 | Ejemplos hipotéticos excesivamente idealizados. | H |
| P099 | Pérdida de coherencia en documentos largos. | H |
| P100 | Contradicciones distantes. | H |
| P101 | Confusión de entidades, fechas o conceptos. | H |
| P102 | Respuestas tangenciales con apariencia de exhaustividad. | H |
| P103 | Autoridades indeterminadas. | O |
| P104 | Ausencia de detalles que sustenten afirmaciones. | O |
| P105 | Cohesión superficial sin continuidad referencial suficiente. | E |

### H. Personalidad, emoción y voz

Referencias orientativas de la familia: S08,S10,S12,S17,S22,S23. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P106 | Tono excesivamente uniforme. | E |
| P107 | Distribución emocional distinta de la humana. | E |
| P108 | Positividad desproporcionada. | E |
| P109 | Neutralidad artificial ante controversias. | H |
| P110 | Diplomacia excesiva. | H |
| P111 | Empatía mediante fórmulas repetidas. | H |
| P112 | Validación emocional mecánica. | H |
| P113 | Falta de voz autoral diferenciada y consistente. | H |
| P114 | Anécdotas personales genéricas o no verificables. | H |
| P115 | Ausencia de referencias culturales espontáneas. | H |
| P116 | Cambios repentinos frente al estilo habitual del autor. | O |
| P117 | Menor variación estilística entre géneros. | E |
| P118 | Prudencia verbal excesiva. | O |
| P119 | Salvedades y advertencias recurrentes. | O |
| P120 | Tono pedagógico fuera de contexto. | H |

### I. Errores, referencias y rastros conversacionales

Referencias orientativas de la familia: S19,G01,W01. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P121 | Referencias bibliográficas inexistentes. | E |
| P122 | DOI inventados. | E |
| P123 | DOI reales asociados a trabajos incorrectos. | E |
| P124 | Autores atribuidos a trabajos que no escribieron. | E |
| P125 | Títulos bibliográficos parcialmente inventados. | E |
| P126 | Fechas, revistas y páginas incorrectas. | E |
| P127 | Citas internas sin correspondencia bibliográfica. | E |
| P128 | Autoidentificación explícita como IA. | O |
| P129 | Instrucciones al usuario residuales. | O |
| P130 | Marcadores de plantilla incompletos. | O |
| P131 | Mensajes de limitaciones del asistente incrustados. | O |
| P132 | Búsquedas supuestamente realizadas sin evidencia. | H |
| P133 | Estadísticas precisas sin origen verificable. | H |
| P134 | Enlaces con parámetros de atribución a plataformas IA; no autentican autoría. | T |
| P135 | Metadatos o historial de generación automática; verificar autenticidad. | T |

### J. Huellas matemáticas y computacionales

Referencias orientativas de la familia: S01,S02,S06,S16,S18,R03-R06,R11-R12. No equivalen a una validación individual de cada fila.

| ID | Patrón candidato | Tipo |
|---|---|:---:|
| P136 | Perplejidad respecto de un modelo de referencia. | E |
| P137 | Variabilidad local de perplejidad. | E |
| P138 | Probabilidad logarítmica de tokens. | E |
| P139 | Posición de tokens en ranking predictivo. | E |
| P140 | Entropía de distribución de probabilidades. | E |
| P141 | Curvatura de probabilidad del texto. | E |
| P142 | Curvatura de probabilidad condicional. | E |
| P143 | Comparación probabilística entre dos modelos. | E |
| P144 | Distribución de n-gramas de caracteres. | E |
| P145 | N-gramas de palabras y categorías gramaticales. | E |
| P146 | Ajuste de frecuencias a la ley de Zipf. | E |
| P147 | Crecimiento del vocabulario según Heaps. | E |
| P148 | Relación frecuencia-longitud de palabras. | E |
| P149 | Distancias estilométricas, por ejemplo Delta de Burrows. | E |
| P150 | Distribución de embeddings. | E |

## 3. Diccionario exploratorio en español

No usar como lista negra. Medir frecuencias normalizadas, contexto y razón de tasas frente a controles humanos del mismo registro. Los ejemplos españoles son candidatos propuestos; traducir hallazgos ingleses no valida palabras españolas. Referencias: S01, S06, S15, G01-G03.

| Familia | Candidatos |
|---|---|
| Importancia | crucial, fundamental, esencial, significativo, primordial, vital, trascendental |
| Innovación | revolucionario, transformador, disruptivo, vanguardista, innovador |
| Complejidad | multifacético, intrincado, complejo, dinámico, holístico, integral |
| Calidad | robusto, óptimo, excepcional, exhaustivo, meticuloso, impecable |
| Cambio | evolución, transformación, paradigma, transición, adaptación |
| Integración | sinergia, convergencia, interconexión, cohesión, ecosistema |
| Desarrollo | potenciar, fomentar, impulsar, optimizar, facilitar, enriquecer |
| Metáforas | tapiz, viaje, puente, pilar, faro, panorama, horizonte |
| Conectores | asimismo, además, no obstante, por consiguiente, en definitiva |
| Conclusiones | en resumen, en conclusión, en última instancia, en síntesis |
| Comercial | solución integral, experiencia única, máximo potencial, valor diferencial |
| Narrativo | testimonio, legado, esencia, huella imborrable, viaje transformador |

## 4. Fundamentos matemáticos y extracción propuesta

- Perplejidad: PPL = exp(-sum(log p(t_i | t_<i))/N). Requiere identificar modelo, revisión, tokenizador, ventana y unidades. No comparar directamente PPL de tokenizadores distintos. Baja PPL no implica IA.
- Burstiness: variabilidad local de sorpresa o longitud de oración, por ejemplo desviación estándar, IQR, cuantiles y coeficiente de variación de palabras por oración. No existe una definición única; registrar la métrica exacta. Ejemplo meramente ilustrativo, no experimental: longitudes 8,23,4,31,13,5,27,10,19,6,34,12 frente a 17,20,18,21,16,19,18,20,17,19,21,18.
- Ranking y entropía: calcular distribución de rangos de tokens observados y entropía H = -sum(p log p), fijando vocabulario, modelo y contexto. GLTR (R06).
- Curvatura: DetectGPT (S18/R03) compara log-probabilidad del original con perturbaciones; Fast-DetectGPT (R04) usa un contraste condicional. Son métodos diferentes; reproducir cada formulación publicada y no mezclarlos sin validación.
- Binoculars (R05): contraste probabilístico de dos modelos; comprobar compatibilidad de tokenizadores, revisiones y calibración.
- Ley de Zipf: f(r) ∝ 1/r^α; estimar exponente y desviación del ajuste con criterio documentado.
- Ley de Heaps: V(N) = K N^β; medir crecimiento léxico y ajuste para longitudes comparables.
- N-gramas: frecuencia por unidad, divergencia entre perfiles y smoothing; separar caracteres, palabras, lemas y POS.
- Riqueza léxica: TTR es sensible a longitud; contrastar MATTR, MTLD y otras alternativas, con tamaño de ventana explícito.
- Delta de Burrows: distancia entre perfiles estandarizados de palabras frecuentes usando medias y desviaciones fijadas en corpus de referencia.
- Embeddings: fijar checkpoint, tokenización, pooling y truncamiento; medir perfiles y distancias sin suponer que similitud equivale a autoría.
- Sintaxis: contar categorías POS, dependencias, profundidades, subordinación, nominalización y patrones con modelo de análisis identificado.
- Semántica: medir repetición entre segmentos, cobertura de entidades y consistencia local/global como candidatos; validar errores del extractor.
- Referencias: comprobar DOI, autores, título, año y fuente primaria; distinguir inexistente, discrepante, inaccesible y no verificada.

## 5. Bibliografía y fuentes primarias (23 entradas)

| ID | Fuente | Año indicado | Aporte |
|---|---|---:|---|
| S01 | [A Systematic Analysis of Linguistic Features (título abreviado)](https://aclanthology.org/2026.findings-aacl.10/) | 2026 | 284 rasgos, 30 LLM, 10 dominios; riqueza léxica en inglés. |
| S02 | [Las leyes estadísticas del lenguaje como marcador de estilo para la detección de textos robóticos en español](https://www.linguamatica.com/index.php/linguamatica/en/article/view/510) | 2026 | Isabel Moyano-Moreno; rasgos independientes de palabras concretas. |
| S03 | [Proyecto ROBOT-TALK — UCM](https://www.ucm.es/robottalk/corpus-robot-talk) | 2026 | Corpus comparativo en español. |
| S04 | [Reconocimiento del origen robótico mediante conocimiento lingüístico](https://erevistas.publicaciones.uah.es/ojs/index.php/linred/es/article/view/3250) | 2026 | Lingüística aplicada a identificación. |
| S05 | [What Distinguishes AI-Generated from Human Writing?](https://www.mdpi.com/2504-2289/10/2/55) | 2026 | Revisión de literatura. |
| S06 | [Stylometric Detection of AI-generated Texts](https://doi.org/10.1093/llc/fqag064) | 2026 | Palabras funcionales y estilometría. |
| S07 | [Assessing AI-generated Academic Writing in Spanish](https://www.castledown.com/journals/lea/article/view/lea.2026.104760) | 2026 | Sintaxis de ChatGPT, Gemini y Claude. |
| S08 | [Exploring Linguistic Fingerprints](https://doi.org/10.1016/j.amper.2026.100258) | 2026 | Léxico, sintaxis, cohesión y errores. |
| S09 | [How Detectable Is Machine-Generated Text?](https://www.mdpi.com/2227-7080/14/11/718) | 2026 | Entrenamiento y controles. |
| S10 | [Do LLMs Write Like Humans?](https://pmc.ncbi.nlm.nih.gov/articles/PMC11874169/) | 2025 | Variación gramatical y retórica. |
| S11 | [Linguistic Characteristics of AI-Generated Text: A Survey](https://arxiv.org/abs/2510.05136) | 2025 | Revisión lingüística. |
| S12 | [Stylometric Comparisons of Creative Writing](https://www.nature.com/articles/s41599-025-05986-3) | 2025 | Narrativa humana y artificial. |
| S13 | [ChatGPT and DeepSeek Stylometric Analysis](https://doi.org/10.1080/23311983.2025.2553162) | 2025 | Diferencias entre modelos. |
| S14 | [Automatically Extracted Linguistic Features](https://www.mdpi.com/2078-2489/16/11/979) | 2025 | Extracción automática. |
| S15 | [Delving into LLM-assisted Writing](https://pubmed.ncbi.nlm.nih.gov/40601754/) | 2025 | Kobak et al.; cambios de frecuencias en resúmenes científicos. |
| S16 | [AI-generated Text Detection: Comprehensive Review](https://doi.org/10.1016/j.cosrev.2025.100793) | 2025 | Métodos, datos y aplicaciones. |
| S17 | [Contrasting Linguistic Patterns](https://doi.org/10.1007/s10462-024-10903-2) | 2024 | Escritura periodística; Muñoz-Ortiz et al. |
| S18 | [DetectGPT](https://proceedings.mlr.press/v202/mitchell23a.html) | 2023 | Curvatura probabilística. |
| S19 | [Fabrication and Errors in Bibliographic Citations](https://www.nature.com/articles/s41598-023-41032-5) | 2023 | Walters y Wilder; referencias inventadas. |
| S20 | [Can AI-Generated Text Be Reliably Detected?](https://arxiv.org/abs/2303.11156) | 2023 | Límites teóricos y prácticos. |
| S21 | [Testing of Detection Tools](https://doi.org/10.1007/s40979-023-00146-z) | 2023 | Fiabilidad de detectores. |
| S22 | [GPT Detectors Are Biased Against Non-native English Writers](https://pubmed.ncbi.nlm.nih.gov/37521038/) | 2023 | Sesgos y falsos positivos. |
| S23 | [Human Heuristics for AI-generated Language Are Flawed](https://pubmed.ncbi.nlm.nih.gov/36881628/) | 2023 | Limitaciones de heurísticas humanas. |

### Guías observacionales y procedencia

| ID | Fuente | Aporte |
|---|---|---|
| G01 | [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) | Guía editorial mutable; ejemplos observacionales, incluidas señales históricas. |
| G02 | [ETBI Digital Library](https://library.etbi.ie/cs/sources2/aisigns) | Guía educativa. |
| G03 | [UCM ROBOT-TALK: recursos](https://www.ucm.es/robottalk/recursos) | Léxico, sintaxis y puntuación en español. |
| W01 | [SynthID-Text, Nature](https://www.nature.com/articles/s41586-024-08025-4) | Marca de agua: familia de evidencia diferente a la estilometría. |

La raya larga fue destacada históricamente por guías editoriales; la búsqueda previa indica que Wikipedia ya la trataba como señal histórica en diciembre de 2026. La página es mutable, no se fijó su revisión exacta; comprobar historial antes de citar ese cambio como hecho reproducible. Las guías comunitarias no sustituyen estudios controlados.

## 6. Repositorios (13)

| ID | Repositorio | Utilidad |
|---|---|---|
| R01 | [statlaws-mgt-es](https://github.com/isabel-mm/statlaws-mgt-es) | Python y características estadísticas españolas. |
| R02 | [RAID](https://github.com/liamdugan/raid) | Robustez entre modelos, dominios y transformaciones. |
| R03 | [DetectGPT](https://github.com/eric-mitchell/detect-gpt) | Curvatura probabilística. |
| R04 | [Fast-DetectGPT](https://github.com/baoguangsheng/fast-detect-gpt) | Probabilidad condicional. |
| R05 | [Binoculars](https://github.com/ahans30/Binoculars) | Comparación de dos modelos, zero-shot. |
| R06 | [GLTR](https://github.com/HendrikStrobelt/detecting-fake-text) | Ranking estadístico de tokens. |
| R07 | [M4](https://github.com/mbzuai-nlp/M4) | Multilingüe, multidominio, multigenerador. |
| R08 | [M4GT-Bench](https://github.com/mbzuai-nlp/M4GT-Bench) | Detección binaria, atribución y autoría mixta. |
| R09 | [MAGE](https://github.com/yafuly/MAGE) | Generalización. |
| R10 | [DetectRL](https://github.com/NLP2CT/DetectRL) | Escenarios cercanos al mundo real. |
| R11 | [LAPD](https://github.com/creator-xi/LAPD) | Huellas de alineamiento y preferencias. |
| R12 | [L2D](https://github.com/Mamba413/L2D) | Aprendizaje de distancias y comparación. |
| R13 | [Awesome AI Detection](https://github.com/textsight/awesome-ai-detection) | Directorio comunitario; no evidencia primaria. |

No se clonaron ni ejecutaron repositorios. No se comprobó commit/tag, licencia completa, dependencias, seguridad ni compatibilidad con la licencia propietaria de XRay. La disponibilidad y descripción de los enlaces provienen de la investigación inicial. Antes de integrar código, consultar licencia de cada archivo, modelo y dataset; no asumir permiso comercial.

## 7. Corpus y conjuntos de datos (7)

| ID | Dataset | Utilidad |
|---|---|---|
| D01 | [ROBOT-TALK](https://www.ucm.es/robottalk/corpus-robot-talk) | Español. |
| D02 | [MULTITuDE](https://aclanthology.org/2023.emnlp-main.616/) | 74.081 textos, 8 modelos, 11 idiomas incluido español. |
| D03 | [AuTexTification](https://portal.odesia.uned.es/en/dataset/autextification-2023) | Noticias, reseñas, redes sociales, tutoriales y textos legales. |
| D04 | [RAID](https://aclanthology.org/2024.acl-long.674/) | Robustez y generalización. |
| D05 | [M4](https://aclanthology.org/2024.eacl-long.83/) | Modelos, idiomas, dominios. |
| D06 | [Statlaws MGT ES](https://zenodo.org/records/24308474) | Rasgos extraídos y resultados. |
| D07 | [ROBOT-TALK OSF](https://osf.io/3ahb7/?view_only=076c6b452d68430e812826d91accd9d0) | Análisis lingüístico; acceso directo no logrado en la búsqueda inicial. |

### Caso prioritario: S02 / R01 / D06

Estudio de Isabel Moyano-Moreno, Universidad de Cádiz, fecha indicada 25-11-2026. La búsqueda inicial reportó 15 características, 630 textos, seis generadores, F1=0,943, ablaciones, falsos positivos, validación cruzada agrupada por artículo y sensibilidad a ventanas. También reportó materiales de replicación con licencia MIT, características extraídas y resultados, pero no el corpus original íntegro. No se ejecutó la réplica; revisar directamente artículo, código, licencia, particiones, lista exacta de rasgos, hiperparámetros y condiciones de acceso al corpus antes de atribuir validez externa o adoptar una implementación. No inferir que las 15 métricas citadas en esta investigación son exactamente las 15 del artículo.

## 8. Priorización técnica (propuesta, no ranking demostrado)

| Prioridad | Familias |
|---|---|
| Muy alta | Riqueza/distribución léxica, longitud de oraciones, embeddings. |
| Alta | N-gramas de caracteres, palabras funcionales, dependencias sintácticas, Zipf/Heaps, curvatura probabilística, ranking/entropía de tokens y repetición gramatical. |
| Media | Coherencia y redundancia semántica, auditoría bibliográfica como canal separado, retórica recurrente. |
| Complementaria | Vocabulario favorito de modelos. |
| Baja | Negritas, emojis, rayas y formato superficial sin respaldo contextual. |

## 9. Arquitectura de investigación compatible con XRay

El README y el [contrato científico](../methodology/SCIENTIFIC_CONTRACT.md) de la rama main fueron consultados en esta publicación. El README describe M17 y una evaluación de autoría opcional del composite congelado. Este documento no afirma su despliegue ni su rendimiento real.

Flujo candidato:

1. Preservar bytes originales y hash criptográfico; crear vistas derivadas identificadas (Unicode, normalización, texto plano, segmentos, tokens, POS).
2. Extraer ocho canales candidatos: léxico, sintaxis, estilometría, semántica, probabilidad, embeddings, auditoría forense de referencias y pragmática/registro.
3. Registrar resultados como evidencias separadas con detector/versionado, localización, configuración, vista, limitaciones y datos de calibración; mantener watermark, Unicode, similitud, manipulación y procedencia como familias distintas.
4. Calibrar cada prueba donde proceda con corpus etiquetado y evaluar su generalización. Presentar un grafo de evidencia y explicación humana, **sin promediar evidencias heterogéneas en un porcentaje universal de IA**.
5. Cualquier nuevo clasificador de autoría necesita un contrato y gate independientes. No sustituir el composite existente. La propuesta original de salida AI_LIKELY / HUMAN_LIKELY / INDETERMINATE se ajusta al contrato real: INCONCLUSIVE es el literal documentado para la evaluación de autoría del composite.
6. Autoría mixta: estudiar ventanas y cambios locales de estilo de forma separada, con anotaciones fiables de segmentos y sin convertir una discontinuidad en prueba de intervención IA.

Estados de evidencia exigidos por el contrato: DETECTED, NOT_DETECTED, INCONCLUSIVE, NOT_TESTABLE, INSUFFICIENT_DATA, ERROR. NOT_TESTABLE nunca equivale a NOT_DETECTED. Ausencia de evidencia de IA no equivale a evidencia positiva de autoría humana. La similitud estilométrica no prueba autoría. Una marca de agua no implica atribución automática a un proveedor.

## 10. Diseño experimental y próximos pasos (propuestas)

- Crear inventario de características con ID P001-P150, descripción, extractor y versión, fórmula, fuentes, tipo de evidencia, idioma, dominio, longitud mínima, vista y confusores. Conservar los candidatos no computables como revisión manual hasta especificarlos.
- Validar las referencias antes de importar dependencias; fijar DOI, autores, títulos, fecha, commit SHA, hash, licencia y origen. Auditar licencias de código, modelos y corpus por separado.
- Desarrollar controles humanos de origen verificable, incluidos autores no nativos y diversidad regional y de estilos. Comparar por tema, género, longitud y fecha. Incluir generación pura, texto humano corregido, traducción, paráfrasis y autoría mixta con etiquetas independientes.
- Separar train/dev/test por fuente, artículo/autor y familia de modelos cuando proceda. Evitar duplicados, leakage temático y selección de características sobre el blind. Congelar umbrales y configuración antes de abrir el test.
- Medir FPR, TPR, ROC-AUC, PR-AUC, F1, TPR a FPR fijo, intervalos de confianza, cobertura/abstención, sensibilidad a longitud, idioma, dominio y transformaciones. F1 no reemplaza FPR ni calibración. Documentar prevalencia y definición exacta de cobertura.
- Medir ablación y dependencia entre rasgos; evitar contar múltiples expresiones correlacionadas como evidencias independientes. Usar baselines simples antes de modelos complejos. Cuantificar errores de segmentación, OCR y análisis sintáctico.
- Evaluar escenarios fuera de distribución (nuevos modelos, otros registros, ediciones, mezclas y cambios temporales), y comprobar deriva mediante corpus nuevos.
- No reutilizar un conjunto ciego ya consumido como test fresco ni modificar umbrales después de ver sus resultados. No publicar resultados ni promover candidatos sin un gate explícito.
- Separar la política HUMAN_LIKELY de la de AI_LIKELY: no fabricarla invirtiendo un umbral. Para cualquier clasificación global, justificar abstención y costes de falsos positivos.
- Auditoría ética: no tomar decisiones disciplinarias solo por detector; ofrecer revisión, explicación y vías de contraste de procedencia. Evitar penalizar ortografía perfecta, estilo literal, vocabulario simple, formalidad, ausencia de emoción, neurodiversidad o uso de listas.

### Ejemplo de registro conceptual (no implementación ni contrato nuevo)

| Campo | Ejemplo |
|---|---|
| feature_id | P077 |
| nombre | Distribución de longitud de oración |
| tipo | E, familia experimental |
| familia | Estilometría |
| vista | Texto segmentado, versión fijada |
| extracción | N.º de palabras por oración; media, mediana, IQR, cuantiles y dispersión |
| confusores | Idioma, género, abreviaturas, segmentación, longitud, edición |
| fuentes | S02, S07, S10 |
| calibración | Pendiente de datos y protocolo |
| estado | No probado; no emitir DETECTED/NOT_DETECTED sin prueba |

## 11. Límites y control de integridad

Este es un inventario bibliográfico exploratorio, no una prueba de eficacia. La búsqueda inicial combinó fuentes de calidad diferente; algunas se consultaron por resumen y OSF no se abrió directamente. No se dispone aquí de capturas, snapshots o transcripción íntegra de los artículos. No se replicaron los estudios, ni se estableció una lista universal de rasgos; las etiquetas E son respaldo orientativo de familias, O son observaciones, H hipótesis y T posibles rastros de origen. Los títulos abreviados deben sustituirse por metadatos bibliográficos verificados antes de una publicación científica. Se conserva la información previa con sus límites y se añade una propuesta técnica explícita, adaptada al contrato científico actual. No se ha modificado código, datos, modelos, configuración ni rama principal mediante este informe.

**Siguiente acción concreta:** auditar S02/R01/D06 y su licencia; fijar los rasgos exactos y diseñar un experimento estilométrico independiente sobre controles españoles sin contaminar los benchmarks existentes.
