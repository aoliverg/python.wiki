El NER és la tecnologia que permet a l'ordinador identificar i classificar paraules que es refereixen a entitats del món real. No només sap que una paraula és un "nom propi", sinó que sap si és una persona, una organització, un lloc o fins i tot una data o una quantitat de diners.
Com funciona a l'spaCy?

L'spaCy utilitza un model estadístic per predir les entitats. Aquestes es guarden a l'atribut doc.ents. Cada entitat té:

    ent.text: El text original (ex: "Generalitat de Catalunya").

    ent.label_: La categoria (ex: ORG).

Programa d'exemple: Extracció d'Entitats

Aquest programa analitza una frase amb diversos noms propis i ens en diu la categoria.
Python

```
import spacy
from spacy import displacy
from pathlib import Path

# 1. Carreguem el model en català
nlp = spacy.load('ca_core_news_md')

# 2. Una frase amb entitats variades
text = """
El president de la Generalitat de Catalunya es va reunir a Barcelona 
amb representants de la Unió Europea el passat 15 de març.
"""

doc = nlp(text)

print(f"Anàlisi NER de: {text.strip()}\n")
print(f"{'Entitat':<30} | {'Categoria':<10} | {'Explicació'}")
print("-" * 70)

# 3. Iterem per les entitats detectades
for ent in doc.ents:
    # spacy.explain ens dóna una descripció de l'etiqueta (en anglès)
    explicacio = spacy.explain(ent.label_)
    print(f"{ent.text:<30} | {ent.label_:<10} | {explicacio}")

# 4. Visualització gràfica (Genera un HTML amb colors per a cada entitat)
html = displacy.render(doc, style="ent", jupyter=False)
Path("ner_visualitzacio.html").write_text(html, encoding="utf-8")

print("\nS'ha generat 'ner_visualitzacio.html'. Obre'l per veure les entitats amb colors!")
```

Si obres l'arxiu html generat (ner_visualitzacio.html) veuràs una cosa com la següent.

<img width="75%" alt="image" src="https://github.com/user-attachments/assets/0dabbad4-89d2-4ec6-bdf5-dd88064047de" />


