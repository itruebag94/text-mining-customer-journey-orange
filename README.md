# Minería de Textos para la Optimización del Customer Journey Map — NutriVida

Este proyecto implementa una arquitectura avanzada de Procesamiento de Lenguaje Natural (NLP) y Minería de Textos utilizando **Orange Data Mining (v3.40.0)**. El objetivo principal es diagnosticar de forma objetiva la experiencia del cliente a lo largo de su interacción con la plataforma digital NutriVida, identificando fricciones operativas y oportunidades clave de personalización.

## 📊 Problema que Resuelve el Flujo
La plataforma operaba de manera similar a un e-commerce genérico, lo que generaba fricciones cognitivas severas en usuarios con requerimientos médicos o dietéticos específicos (como diabetes, hipertensión o embarazo). 

Este flujo de trabajo procesa de forma sistemática un corpus masivo de **40,000 registros** (reseñas, comentarios y mensajes en medios sociales) para extraer automáticamente:
1. Temas recurrentes e hilos conductores de la experiencia.
2. Emociones y polaridades asociadas al servicio mediante análisis de sentimientos.
3. Puntos de dolor (*pain points*) y necesidades latentes de los usuarios.

## 🛠️ Arquitectura de Datos y Widgets Principales

El flujo de trabajo establece una tubería de procesamiento visual estructurada de la siguiente manera:

![Arquitectura del Flujo en Orange](Text_Mining.png)

* **CSV File Import & Corpus:** Ingesta y transformación de los 40,000 registros tabulares en estructuras documentales legibles por el sistema.
* **Preprocess Text:** Fase crítica de limpieza algorítmica donde se eliminan signos de puntuación, URLs y *stop words* (usando el archivo `stopwords_en.txt`). Adicionalmente, aplica normalización a minúsculas y **lematización** morfológica para consolidar raíces de palabras y reducir la dimensionalidad.
* **Bag of Words:** Vectorización numérica del texto preprocesado mediante una matriz término-documento basada en frecuencias de aparición.
* **Sentiment Analysis:** Clasificación algorítmica de la polaridad de las opiniones (positivas, negativas y neutras) indexadas por tipo de cliente.
* **Select Rows (Bifurcación de Sentimientos):** Filtrado selectivo para aislar de forma independiente los comentarios positivos de las quejas o fricciones.
* **Topic Modelling (LDA/LSA):** Instancias paralelas configuradas para identificar clústeres temáticos globales, tópicos de satisfacción y puntos críticos de fricción operativa.
* **Word Cloud & Corpus Viewer:** Componentes de visualización interactiva que dimensionan el peso semántico de los conceptos clave y permiten auditar los textos originales.

## 🧠 Conclusiones Clave del Análisis
* **Clientes Satisfechos:** Valoran la navegación fluida (*easy navigate*), la rapidez de entregas (*quick delivery*) y la claridad informativa (*clear nutritional info*).
* **Puntos de Dolor (*Pain Points*):** La fricción no radica en la calidad del producto alimentario, sino en la incertidumbre informativa y la falta de validación de seguridad durante el registro, búsqueda de productos y confirmación de órdenes para pacientes clínicos.
* **Estrategia Recomendada:** Implementar un *onboarding inteligente* que automatice la personalización nutricional desde el inicio y proporcione bucles de retroalimentación de seguridad médica.

---
*Nota: Este proyecto forma parte del bloque de Transformación Digital de Procesos de mi programa de Máster. El dataset original se encuentra protegido/ignorado por políticas de tamaño y privacidad.*