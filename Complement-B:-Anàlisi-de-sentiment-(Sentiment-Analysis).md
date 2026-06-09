L'anàlisi de sentiment és una branca del Processament del Llenguatge Natural que s'encarrega de determinar la càrrega emocional d'un text. En lloc d'analitzar quines parts de l'oració són noms o verbs, intentem esbrinar si l'opinió expressada és positiva, negativa o neutra.

Per fer-ho, combinarem la potència de spaCy amb la llibreria Transformers de Hugging Face utilitzant un model multilingüe anomenat nlptown/bert-base-multilingual-uncased-sentiment. Aquest model puntua el text en una escala d'1 a 5 estrelles:

* 1 i 2 estrelles: Sentiment negatiu.
* 3 estrelles: Sentiment neutre o mixt.
* 4 i 5 estrelles: Sentiment positiu.

Veiem això implementat en el següent programa (programa-12.17-cat.py)

```
import spacy
from transformers import pipeline

# 1. Carreguem el model de spaCy (per a la part lingüística)
nlp = spacy.load('ca_core_news_md')

# 2. Creem un "pipeline" d'anàlisi de sentiment (model multilingüe de Hugging Face)
# Aquest model ha estat entrenat amb milions de ressenyes en diversos idiomes
sentiment_analysis = pipeline("sentiment-analysis", model="nlptown/bert-base-multilingual-uncased-sentiment")

# 3. Analitzem algunes frases
frases = [
    "Aquest restaurant és fantàstic, el menjar és boníssim!",
    "No m'ha agradat gens el servei, ha estat molt lent.",
    "El llibre està bé, però el final és una mica avorrit.",
    "La pel·lícula és realment avorrida, hagués sortit del cinema als 10 minuts.",
    "He anat a l'escola a les vuit."
]

print(f"{'Frase':<55} | {'Estrelles':<10}")
print("-" * 70)

for text in frases:
    # Passem el text pel model de sentiment
    resultat = sentiment_analysis(text)[0]
    
    # El model 'nlptown' ens torna puntuacions d'1 a 5 estrelles
    label = resultat['label']
    score = resultat['score']
    
    print(f"{text[:53]:<55} | {label:<10} (confiança: {score:.2f})")
```

Que ofereix la següent sortida:

```
Frase                                                   | Estrelles 
----------------------------------------------------------------------
Aquest restaurant és fantàstic, el menjar és boníssim   | 5 stars    (confiança: 0.85)
No m'ha agradat gens el servei, ha estat molt lent.     | 2 stars    (confiança: 0.63)
El llibre està bé, però el final és una mica avorrit.   | 3 stars    (confiança: 0.73)
La pel·lícula és realment avorrida, hagués sortit del   | 1 star     (confiança: 0.69)
He anat a l'escola a les vuit.                          | 3 stars    (confiança: 0.23)
```

