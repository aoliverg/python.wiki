El NER és la tecnologia que permet a l'ordinador identificar i classificar paraules que es refereixen a entitats del món real. No només sap que una paraula és un "nom propi", sinó que sap si és una persona, una organització, un lloc o fins i tot una data o una quantitat de diners.


## NER a spaCy

L'spaCy utilitza un model estadístic per predir les entitats. Aquestes es guarden a l'atribut doc.ents. Cada entitat té:

    ent.text: El text original (ex: "Generalitat de Catalunya").

    ent.label_: La categoria (ex: ORG).

Programa d'exemple: Extracció d'Entitats

Aquest programa analitza una frase amb diversos noms propis i ens en diu la categoria (programa-12.15-cat.py).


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

Que ofereix la següent sortida per pantalla:

```
Anàlisi NER de: El president de la Generalitat de Catalunya, Salvador Illa, es va reunir a Barcelona 
amb representants de la Unió Europea el passat 15 de març.

Entitat                        | Categoria  | Explicació
----------------------------------------------------------------------
Generalitat de Catalunya       | ORG        | Companies, agencies, institutions, etc.
Salvador Illa                  | PER        | Named person or family.
Barcelona                      | LOC        | Non-GPE locations, mountain ranges, bodies of water
Unió Europea                   | ORG        | Companies, agencies, institutions, etc.

S'ha generat 'ner_visualitzacio.html'. Obre'l per veure les entitats amb colors!
```

Si obres l'arxiu html generat (ner_visualitzacio.html) veuràs una cosa com la següent.

<img width="75%" alt="image" src="https://github.com/user-attachments/assets/0dabbad4-89d2-4ec6-bdf5-dd88064047de" />

## Personalització de NER

De vegades, el model estàndard de l'spaCy no detecta paraules molt específiques (com argot, noms de productes d'una empresa o termes tècnics) o volem crear categories que no existeixen (com FRUITA o ASSIGNATURA).

Per fer-ho, utilitzem l'EntityRuler, que ens permet definir patrons personalitzats.

* Afegir paraules a categories existents. Si l'spaCy no detecta que "La Grossa" és una organització o un esdeveniment, li podem dir explícitament.
2. Inventar categories noves. Podem crear etiquetes pròpies. Per exemple, en un entorn educatiu, podríem voler detectar codis de cursos o noms d'assignatures.

En aquest programa (programa-12.16-cat.py), ens inventarem la categoria PLAT per detectar gastronomia catalana que el model normal no coneix.

```
import spacy
from spacy import displacy
from pathlib import Path

# 1. Carreguem el model normal
nlp = spacy.load('ca_core_news_md')

# 2. Creem el component EntityRuler i l'afegim ABANS del NER estadístic
# Això fa que les nostres regles tinguin prioritat
ruler = nlp.add_pipe("entity_ruler", before="ner")

# 3. Definim els nostres patrons personalitzats
patterns = [
    {"label": "PLAT", "pattern": "pa amb tomàquet"},
    {"label": "PLAT", "pattern": "escudella i carn d'olla"},
    {"label": "PLAT", "pattern": [{"LOWER": "crema"}, {"LOWER": "catalana"}]},
    {"label": "ORG", "pattern": "Universitat Oberta de Catalunya"} # Afegim una a una categoria existent
]

ruler.add_patterns(patterns)

# 4. Provem el sistema personalitzat
text = "A la Universitat Oberta de Catalunya hem dinat escudella i carn d'olla i de postres crema catalana."
doc = nlp(text)

print(f"Anàlisi personalitzada:\n")
for ent in doc.ents:
    print(f"Entitat: {ent.text:<30} | Categoria: {ent.label_}")
    
# 5. Visualització gràfica (Genera un HTML amb colors per a cada entitat)
html = displacy.render(doc, style="ent", jupyter=False)
Path("ner_visualitzacio2.html").write_text(html, encoding="utf-8")

print("\nS'ha generat 'ner_visualitzacio2.html'. Obre'l per veure les entitats amb colors!")
```

Que ofereix la següent sortida per pantalla:

```
Anàlisi personalitzada:

Entitat: Universitat Oberta de Catalunya | Categoria: ORG
Entitat: escudella i carn d'olla        | Categoria: PLAT
Entitat: crema catalana                 | Categoria: PLAT

S'ha generat 'ner_visualitzacio2.html'. Obre'l per veure les entitats amb colors!
```

Si ara obrim l'arxiu ner_visualitzacio2.html veurem una cosa com aquesta:

<img width="75%" alt="image"  src="https://github.com/user-attachments/assets/1485f8a5-6b6b-4b4f-b9a8-e01c2d04df1c" />


Com has vist al codi, podem definir els patrons de dues maneres:

* Text directe: "pa amb tomàquet" (busca la frase exacta).
* Diccionaris de trets: [{"LOWER": "crema"}, {"LOWER": "catalana"}]. Això és molt potent perquè detectarà "Crema Catalana", "crema catalana" o "CREMA CATALANA" indistintament.

Fixa't que 

`ruler = nlp.add_pipe("entity_ruler", before="ner")`

hem especificat `before="ner"`.

Si posem el EntityRuler abans del ner estadístic, les nostres regles "guanyen". Si el model dubtava de si "Crema Catalana" era una persona o un lloc, la nostra regla de PLAT s'aplicarà primer i resoldrà el conflicte.
