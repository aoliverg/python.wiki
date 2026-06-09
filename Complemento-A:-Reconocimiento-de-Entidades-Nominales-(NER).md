El NER (Named Entity Recognition) es la tecnología que permite al ordenador identificar y clasificar palabras que se refieren a entidades del mundo real. No solo sabe que una palabra es un "nombre propio", sino que sabe si es una persona, una organización, un lugar o incluso una fecha o una cantidad de dinero.


## NER en spaCy

spaCy utiliza un model estadístico para predecir las entidades. Estas se guardan en el atributo doc.ents. Cada entidad tiene:

* `ent.text`: El texto original (ej: "Gobierno de España").
* `ent.label_`: La categoría (ej: ORG).

Programa de ejemplo: Extracción de Entidades

Este programa analiza una frase con varios nombres propios y nos indica su categoría (programa-12.15-spa.py).


```
import spacy
from spacy import displacy
from pathlib import Path

# 1. Cargamos el modelo en castellano
nlp = spacy.load('es_core_news_md')

# 2. Una frase con entidades variadas
text = """
El presidente del Gobierno se reunió en Madrid 
con representantes de la Unión Europea el pasado 15 de marzo.
"""

doc = nlp(text)

print(f"Análisis NER de: {text.strip()}\n")
print(f"{'Entidad':<30} | {'Categoría':<10} | {'Explicación'}")
print("-" * 70)

# 3. Iteramos por las entidades detectadas
for ent in doc.ents:
    # spacy.explain nos da una descripción de la etiqueta (en inglés)
    explicacio = spacy.explain(ent.label_)
    print(f"{ent.text:<30} | {ent.label_:<10} | {explicacio}")

# 4. Visualización gráfica (Genera un HTML con colores para cada entidad)
html = displacy.render(doc, style="ent", jupyter=False)
Path("ner_visualizacion.html").write_text(html, encoding="utf-8")

print("\nSe ha generado 'ner_visualizacion.html'. ¡Ábrelo para ver las entidades en colores!")
```

Que ofrece la siguiente salida por pantalla:

```
Entidad                        | Categoría  | Explicación
----------------------------------------------------------------------
Gobierno                       | LOC        | Non-GPE locations, mountain ranges, bodies of water
Madrid                         | LOC        | Non-GPE locations, mountain ranges, bodies of water
Unión Europea                  | ORG        | Companies, agencies, institutions, etc.
```

Si abres el archivo HTML generado (ner_visualizacion.html) verás algo como lo siguiente:

<img height="75" alt="image" src="https://github.com/user-attachments/assets/8f5d850c-3cf3-4e18-ab3b-f00ca0dde0e0" />


## Personalización de NER

A veces, el modelo estándar de spaCy no detecta palabras muy específicas (como jerga, nombres de productos de una empresa o términos técnicos) o queremos crear categorías que no existen (como FRUTA o ASIGNATURA).

Para hacerlo, utilizamos el EntityRuler, que nos permite definir patrones personalizados.

    Añadir palabras a categorías existentes: Si spaCy no detecta que un nombre comercial específico es una organización o un evento, se lo podemos indicar explícitamente.

    Inventar categorías nuevas: Podemos crear etiquetas propias. Por ejemplo, en un entorno educativo, podríamos querer detectar códigos de cursos o nombres de asignaturas.

En este programa (programa-12.16-spa.py), nos inventaremos la categoría PLATO para detectar elementos de la gastronomía que el modelo normal no reconoce de entrada.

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

Que ofrece la siguiente salida:

```
Análisis personalizado:

Entidad: Universitat Oberta de Catalunya | Categoría: ORG
Entidad: escudella y carne de olla      | Categoría: PLATO
Entidad: crema catalana                 | Categoría: PLATO
```

Si ara obrim l'arxiu ner_visualitzacio2.html veurem una cosa com aquesta:

<img height="75" alt="image" src="https://github.com/user-attachments/assets/2f607f10-9e5b-47ba-af0f-a2d0d61d8f86" />

Si ahora abrimos el archivo ner_visualizacion2.html veremos algo como esto:

Como has visto en el código, podemos definir los patrones de dos maneras:

* Texto directo: "pan con tomate" o "escudella y carne de olla" (busca la frase exacta).
* Diccionarios de rasgos: [{"LOWER": "crema"}, {"LOWER": "catalana"}]. Esto es muy potente porque detectará "Crema Catalana", "crema catalana" o "CREMA CATALANA" indistintamente.

Fíjate en que al escribir:

`ruler = nlp.add_pipe("entity_ruler", before="ner")`

hemos especificado `before="ner"`.

Si colocamos el `EntityRuler` antes del ner estadístico, nuestras reglas "ganan". Si el modelo dudaba de si "Crema Catalana" era una persona o un lugar, nuestra regla de PLATO se aplicará primero y resolverá el conflicto automáticamente.
