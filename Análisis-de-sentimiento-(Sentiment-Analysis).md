El análisis de sentimiento es una rama del Procesamiento del Lenguaje Natural que se encarga de determinar la carga emocional de un texto. En lugar de analizar qué partes de la oración son nombres o verbos, intentamos averiguar si la opinión expresada es positiva, negativa o neutra.

Para hacerlo, combinaremos la potencia de spaCy con la librería Transformers de Hugging Face utilizando un model multilingüe llamado nlptown/bert-base-multilingual-uncased-sentiment. Este modelo puntúa el texto en una escala de 1 a 5 estrellas:

* 1 y 2 estrellas: Sentimiento negativo.
* 3 estrellas: Sentimiento neutro o mixto.
* 4 y 5 estrellas: Sentimiento positivo.

Veamos la implementación en el siguiente programa (programa-12.17-spa.py)

```
import spacy
from transformers import pipeline

# 1. Cargamos el modelo de spaCy (para la parte lingüística)
nlp = spacy.load('es_core_news_md')

# 2. Creamos un "pipeline" de análisis de sentimiento (modelo multilingüe de Hugging Face)
# Este modelo ha sido entrenado con millones de reseñas en varios idiomas
sentiment_analysis = pipeline("sentiment-analysis", model="nlptown/bert-base-multilingual-uncased-sentiment")

# 3. Analizamos algunas frases
frases = [
    "¡Este restaurante es fantástico, la comida está buenísima!",
    "No me ha gustado nada el servicio, ha sido muy lento.",
    "El libro está bien, pero el final es un poco aburrido.",
    "La película es realmente aburrida, hubiera salido del cine a los 10 minutos.",
    "He ido a la escuela a las ocho."
]

print(f"{'Frase':<55} | {'Estrellas':<10}")
print("-" * 75)

for text in frases:
    # Pasamos el texto por el modelo de sentimiento
    resultado = sentiment_analysis(text)[0]
    
    # El modelo 'nlptown' nos devuelve puntuaciones de 1 a 5 estrellas
    label = resultado['label']
    score = resultado['score']
    
    print(f"{text[:53]:<55} | {label:<10} (confianza: {score:.2f})")
```

Que ofrece la siguiente salida:

```
Frase                                                   | Estrellas 
---------------------------------------------------------------------------
¡Este restaurante es fantástico, la comida está buení   | 5 stars    (confianza: 0.89)
No me ha gustado nada el servicio, ha sido muy lento.   | 1 star     (confianza: 0.67)
El libro está bien, pero el final es un poco aburrido   | 3 stars    (confianza: 0.77)
La película es realmente aburrida, hubiera salido del   | 1 star     (confianza: 0.73)
He ido a la escuela a las ocho.                         | 3 stars    (confianza: 0.23)
```