# Llista de possibles projectes

### Proposta 1. Models de creació d'imatges

[cite_start]A l'assignatura hem treballat amb alguns models de generació de text i traducció, pero alguns models són capaços de generar imatges[cite: 3]. [cite_start]Alguns d'aquests models són de mida petita i poden funcionar en ordinadors fins i tot sense GPU[cite: 4].

[cite_start]En aquest projecte us proposo explorar les possibilitats de creació d'imatges amb diferents models locals que pugueu trobar a HuggingFace[cite: 5]. [cite_start]A partir del petit programa de prova que us proporciono, podeu explorar altres models, analitzar els biaxos en la generació d'imatges, explorar prompts per millorar la qualitat de les imatges, etc. [cite: 6]

[cite_start]En aquest fragment de codi es controla la seguretat en la creació d'imatges, per evitar la generació d'imatges poc adequades[cite: 7]. [cite_start]Ara mateix està en None, així que pot generar qualsevol tipus d'imatge[cite: 8]. [cite_start]Podeu explorar com activar el control d'imatges i analitzar com funciona, si genera falsos positius, etc. [cite: 9]

```python
pipe.safety_checker = None
pipe.feature_extractor = None
```

[cite_start]A partir de l'exemple també podeu fer un petit programa amb interfície visual[cite: 12].

#### Programa d'exemple:

```python
import torch
from diffusers import LCMScheduler, AutoPipelineForText2Image

model_id = "Lykon/dreamshaper-7"
adapter_id = "latent-consistency/lcm-lora-sdv1-5"

pipe = AutoPipelineForText2Image.from_pretrained(model_id, torch_dtype=torch.float16, variant="fp16")
pipe.scheduler = LCMScheduler.from_config(pipe.scheduler.config)

# Si tens GPU
# pipe.to("cuda")
# Si no tens GPU
pipe.to("cpu")

pipe.safety_checker = None
pipe.feature_extractor = None

# load and fuse lcm lora
pipe.load_lora_weights(adapter_id)
pipe.fuse_lora()

prompt = "A image of a sunset over the sea."

# disable guidance_scale by passing 0
image = pipe(prompt=prompt, num_inference_steps=4, guidance_scale=0).images[0]

# --- AQUÍ TENS LA LÍNIA PER GUARDAR ---
image.save("image.png")

print("Imatge generada i guardada correctament")
```

[cite_start]Aquest programa generaria una imatge semblant a aquesta[cite: 35]:

*(Imatge d'un cel de posta de sol sobre el mar)*

---

### Proposta 2: Anàlisi de sentiment

[cite_start]En aquest projecte, s'utilitzaran models d'IA per identificar si un text (una piulada, una ressenya d'una pel·lícula o un comentari de YouTube) expressa una opinió positiva, negativa o neutra[cite: 37].

#### L'objectiu del projecte
[cite_start]Podeu explorar com les màquines "entenen" les emocions humanes[cite: 39]. [cite_start]Podeu analitzar biaixos (per exemple, si el model s'equivoca amb el sarcasme), comparar com funciona el model en català o castellano vs. anglès, o crear una eina que analitzi un fitxer sencer de comentaris i en faci un gràfic resum[cite: 39].

#### Programa d'exemple:
[cite_start]Aquest codi fa servir la llibreria `transformers` de HuggingFace, que és l'estàndard actual de la indústria[cite: 41].

```python
from transformers import pipeline

# Carreguem un model preparat per a l'anàlisi de sentiments
# Aquest model en concret és multilingüe (funciona en català, castellà, anglès...)
classifier = pipeline("sentiment-analysis", model="lxyuan/distilbert-base-multilingual-cased-sentiments-student")

# Textos de prova
textos = [
    "Aquesta classe de Python és la millor del món!",
    "No m'ha agradat gens el menjar d'aquest restaurant.",
    "Avui fa un dia normal, ni fred ni calor."
]

print("--- Resultats de l'anàlisi ---")

for t in textos:
    resultat = classifier(t)[0]
    label = resultat['label']
    score = resultat['score']

    print(f"Text: {t}")
    print(f"Sentiment: {label} (Confiança: {score:.2f})")
    print("-" * 30)
```

#### Reptes:
* [cite_start]**Sarcasme:** Proveu una frase com *"M'encanta que se m'hagi espatllat el cotxe just avui"*[cite: 61]. [cite_start]El model ho detecta correctament? [cite: 62]
* [cite_start]**Anàlisi de dades:** En lloc d'una llista manual, feu que el programa llegeixi un fitxer `.txt` o `.csv` amb moltes frases i calculi el percentatge de positivitat general[cite: 63].
* [cite_start]**Interfície gràfica:** Feu servir una llibreria com `Gradio` o `Tkinter` perquè l'usuari pugui escriure el text en una caixa i veure una icona (😊 o 😡) segons el resultat[cite: 64].

---

### Proposta 3: Un noticiari meteorològic propi

[cite_start]En aquest projecte, podeu crear una eina que connecta Python amb el món real[cite: 66]. [cite_start]Podeu fer un programa que no només digui quin temps fa ara mateix, sinó que processi dades futures per donar consells o generar informes setmanals[cite: 67].

#### L'objectiu del projecte
[cite_start]Aprendre a treballar amb `API` (com demanar dades a internet), gestionar el format `JSON` (com es transmet la informació) i utilitzar `bucles i objectes de data` per organitzar la informació[cite: 69].

#### Programa d'exemple:
[cite_start]Aquest script busca una ciutat, mostra la temperatura actual i després imprimeix la previsió dels propers 7 dies[cite: 71].

```python
import requests
from datetime import datetime

def informacio_meteorologica(ciutat):
    # 1. GEOLOCALIZACIÓ: Convertim el nom de la ciutat en coordenades
    url_geo = f"[https://geocoding-api.open-meteo.com/v1/search?name=](https://geocoding-api.open-meteo.com/v1/search?name=){ciutat}&count=1&language=ca"
    geo_res = requests.get(url_geo).json()

    if not geo_res.get('results'):
        return "No s'ha trobat la ciutat."

    lat = geo_res['results'][0]['latitude']
    lon = geo_res['results'][0]['longitude']
    nom = geo_res['results'][0]['name']

    # 2. CONSULTA DEL TEMPS: Actual i previsió de 7 dies
    url_temps = f"[https://api.open-meteo.com/v1/forecast?latitude=](https://api.open-meteo.com/v1/forecast?latitude=){lat}&longitude={lon}&current_weather=true&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=auto"
    res = requests.get(url_temps).json()

    # Dades actuals
    actual = res['current_weather']
    print(f"\n--- EL TEMPS A {nom.upper()} ARA MATEIX ---")
    print(f"Temperatura: {actual['temperature']}°C")
    print(f"Vent: {actual['windspeed']} km/h")

    # Dades setmanals (Previsió)
    previsio = res['daily']
    print(f"\n--- PREVISIÓ PER ALS PROPERS DIES ---")

    for i in range(len(previsio['time'])):
        # Formatem la data perquè sigui llegible
        data_obj = datetime.strptime(previsio['time'][i], "%Y-%m-%d")
        data_text = data_obj.strftime("%d/%m (%A)")

        t_max = previsio['temperature_2m_max'][i]
        t_min = previsio['temperature_2m_min'][i]
        pluja = previsio['precipitation_probability_max'][i]

        # Afegim una petita icona segons la pluja
        icona = "☔" if pluja > 50 else "☀️"

        print(f"{data_text}: {t_min}°C a {t_max}°C | Pluja: {pluja}% {icona}")

# Execució
ciutat_usuari = input("Escriu el nom d'una ciutat: ")
informacio_meteorologica(ciutat_usuari)
```

#### Conceptes que se treballen:
* [cite_start]**Consum d'APIs:** Com utilitzar la llibreria `requests` per portar dades externes al seu codi[cite: 108].
* [cite_start]**Estructures de dades complexes:** L'API torna un diccionari que conté llistes[cite: 109]. [cite_start]L'alumne ha d'aprendre a navegar per `dades['daily']['temperature_2m_max'][0]`[cite: 110].
* [cite_start]**Gestió de dates amb `datetime`:** Entendre que el format de l'ordinador (`2024-05-20`) es pot transformar en un format humà (`20/05 Dilluns`)[cite: 111].
* [cite_start]**Lògica Condicional:** Crear alertes basades en dades (si la pluja és > 50%, posar l'icona del paraigua)[cite: 112].

#### Reptes:
* [cite_start]**Exportar a CSV:** En lloc d'imprimir-ho, guardar la previsió en un fitxer `.csv` que es pugui obrir amb Excel[cite: 114].
* [cite_start]**Selector d'idiomes:** Fer que l'usuari pugui triar si vol rebre l'informe en català, castellà o anglès[cite: 115].
* [cite_start]**Recomanador de roba:** Crear una funció que, segons la temperatura de demà, et digui: *"Agafa abric"*, *"Porta samarreta de màniga curta"* o *"No oblidis el paraigua"*[cite: 116].
* [cite_start]**Interfície gràfica**[cite: 117].

---

### Proposta 4. Manipulació d'arxius PDF

[cite_start]En aquest projecte, podeu crear un script capaç de fer operacions de "cirurgia" documental[cite: 119]. [cite_start]Utilitzarem la llibreria `PyPDF2` (cal instal·lar-la amb `pip install PyPDF2`)[cite: 120].

#### Programa d'exemple:
[cite_start]Aquest codi conté dues funcions molt potents que treballen amb la noció de "lectura, selecció i escriptura"[cite: 122].

```python
from PyPDF2 import PdfReader, PdfWriter

def inserir_pdf_al_mig(original, per_inserir, posicio_insercio):
    """Insereix tot el contingut d'un PDF dins d'un altre en una posició específica."""
    reader_orig = PdfReader(original)
    reader_ins = PdfReader(per_inserir)
    writer = PdfWriter()

    # 1. Copiem les pàgines de l'original fins a la posició d'inserció
    for i in range(posicio_insercio):
        writer.add_page(reader_orig.pages[i])

    # 2. Inserim TOTES les pàgines del segon PDF
    for page in reader_ins.pages:
        writer.add_page(page)

    # 3. Copiem la resta de pàgines de l'original
    for i in range(posicio_insercio, len(reader_orig.pages)):
        writer.add_page(reader_orig.pages[i])

    with open("pdf_combinat.pdf", "wb") as f:
        writer.write(f)
    print("PDF inserit correctament!")

def substituir_pagina(original, per_substituir, num_pagina_a_canviar):
    """Substitueix una pàgina concreta de l'original per la primera pàgina d'un altre PDF."""
    reader_orig = PdfReader(original)
    reader_sub = PdfReader(per_substituir)
    writer = PdfWriter()

    for i in range(len(reader_orig.pages)):
        if i == num_pagina_a_canviar:
            # En lloc de la pàgina original, posem la primera del nou fitxer
            writer.add_page(reader_sub.pages[0])
        else:
            writer.add_page(reader_orig.pages[i])

    with open("pdf_substituit.pdf", "wb") as f:
        writer.write(f)
    print(f"Pàgina {num_pagina_a_canviar} substituïda com èxit!")

# --- EXEMPLES D'ÚS ---
# inserir_pdf_al_mig("treball_final.pdf", "annexos.pdf", 5)
# substituir_pagina("factura_vella.pdf", "correccio.pdf", 0)
```

#### Conceptes interessants a tenir en compte:
* [cite_start]**Lògica de flux:** Heu de visualitzar que crear un PDF nou és com "anar posant fulls en una carpeta buida" (`writer`)[cite: 159]. [cite_start]L'ordre en què feu els `add_page` es vital[cite: 160].
* [cite_start]**L'error de l'índex:** Què passa si l'usuari vol inserir un PDF a la pàgina 10, pero el document original només en té 5? [cite: 161] [cite_start]Fer un control d'errors amb `if/else` o `try/except` és un bon exercici[cite: 162].
* [cite_start]**Modularitat:** En lloc de tenir un codi que ho fa tot seguit, aprenen a crear `funcions` independents que poden reutilitzar[cite: 163].

#### Reptes:
* [cite_start]**Interfície de menú:** Podeu hacer un petit menú per consola[cite: 165]:
    1. [cite_start]Unir PDFs [cite: 166]
    2. [cite_start]Substituir una pàgina [cite: 167]
    3. [cite_start]Sortir [cite: 168]
* [cite_start]**Afegir marcadors**[cite: 169].
* [cite_start]**Interfície gràfica visual**[cite: 170].

---

### Projecte 5: Analitzador de so en temps real

[cite_start]Aquest projecte consisteix a crear un oscil·loscopi (per veure l'ona) i un analitzador d'espectre (per veure les freqüències) que funcionen en directe utilitzant el micròfon de l'ordinador[cite: 172].

#### 1. Com entén Python el so?
* [cite_start]El so que arriba al micròfon és una ona analògica[cite: 174].
* [cite_start]La targeta de so la converteix en una llista de números (mostres)[cite: 175].
* [cite_start]**Sample Rate (FS):** Hem definit 44.100 Hz[cite: 176]. [cite_start]Això vol dir que Python "escolta" 44.100 números cada segon[cite: 176].
* [cite_start]**Blocs de dades:** En lloc de processar els números d'un en un (que seria molt lent), els agrupem en paquets de 1.024 mostres[cite: 177].

#### 2. El concepte de "Callback" (Programació reactiva)
[cite_start]Aquest programa no funciona de dalt a baix com els habituals[cite: 179]. [cite_start]Utilitza una funció anomenada `callback`[cite: 179]. [cite_start]Mentre el programa principal dibuixa els gràfics, el micròfon està "en segon pla"[cite: 180]. [cite_start]Cada vegada que el micròfon té 1.024 números nous, truca a la funció `audio_callback` i li diu: *"Ei, aquí tens dades noves, fes-ne el que vulguis"*[cite: 181].

#### 3. La màgia de la FFT (Transformada de Fourier)
[cite_start]Aquesta és la part més potent del projecte[cite: 182]. [cite_start]L'ona (el gràfic blau) ens diu com és de fort el so, però no quines notes hi ha[cite: 183]. [cite_start]La FFT (*Fast Fourier Transform*) és un algoritme matemàtic que agafa l'ona i ens diu quina part és greu (baixos) i quina part és aguda (alts)[cite: 184]. [cite_start]Gràcies a `numpy.fft`, podem descompondre el so en mil·lisegons[cite: 185]. [cite_start]Si fas un xiulet molt agut, veuràs com apareix una "muntanya" a la dreta del gràfic rosa[cite: 186].

#### 4. Animació en directe amb Matplotlib
[cite_start]Normalmente, els gràfics de Python són estàtics[cite: 187]. [cite_start]Aquí fem servir `FuncAnimation` [cite: 188][cite_start]: aquesta funció redibuixa la finestra unes 30 vegades per segon[cite: 189]. [cite_start]És la mateixa lògica que fa servir un videojoc o una pel·lícula per crear la sensació de moviment fluid[cite: 190].

#### Programa d'exemple:

```python
import sounddevice as sd
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

# --- CONFIGURACIÓ ---
FS = 44100  # Freqüència de mostreig (estàndard de CD)
MIDA_BLOC = 1024  # Quantes mostres analitzem cada vegada
DURADA_FINESTRA = 200  # Quantes dades mostrem al gràfic de l'ona

# Creem la figura com dos gràfics (Ona i Espectre)
fig, (ax_ona, ax_freq) = plt.subplots(2, 1, figsize=(10, 7))

# Configurem el gràfic de l'ona
x_ona = np.arange(0, MIDA_BLOC)
line_ona, = ax_ona.plot(x_ona, np.zeros(MIDA_BLOC), color='cyan')
ax_ona.set_ylim(-0.1, 0.1) # Sensibilitat del micròfon
ax_ona.set_title("Senyal del Micrófono (Ona)")
ax_ona.axis('off')

# Configurem el gràfic de l'espectre
x_freq = np.linspace(0, FS/2, MIDA_BLOC//2)
line_freq, = ax_freq.plot(x_freq, np.zeros(MIDA_BLOC//2), color='magenta')
ax_freq.set_xlim(0, 4000)  # Fins a 4kHz (on es concentra la veu humana)
ax_freq.set_ylim(0, 1)
ax_freq.set_title("Anàlisi de Freqüències (Espectre)")

# Variable per guardar les dades que arriben
dades_audio = np.zeros(MIDA_BLOC)

def audio_callback(indata, frames, time, status):
    """Aquesta funció s'executa cada vegada que el micròfon té dades noves."""
    global dades_audio
    # Agafem només el primer canal (mono)
    dades_audio = indata[:, 0]

def actualitzar_grafic(frame):
    """Actualitza les línies del gràfic amb les dades actuals."""
    # 1. Actualitzar Ona
    line_ona.set_ydata(dades_audio)

    # 2. Calcular FFT (Espectre)
    fft_data = np.abs(np.fft.fft(dades_audio))[:MIDA_BLOC//2]
    line_freq.set_ydata(fft_data)

    # 3. Dibuixar una barra de volum a la consola (opcional)
    volumen = np.linalg.norm(dades_audio) * 10
    print(f"Volum: {'█' * int(volumen)}", end='\r')

    return line_ona, line_freq

# Iniciem l'entrada de so
stream = sd.InputStream(channels=1, samplerate=FS, callback=audio_callback, blocksize=MIDA_BLOC)

with stream:
    # Animació de Matplotlib per refrescar la pantalla
    ani = FuncAnimation(fig, actualitzar_grafic, interval=30, blit=True)
    plt.tight_layout()
    plt.show()
```

[cite_start]A la pantalla apareix una finestra com aquesta[cite: 239]:

*(Interfície de Matplotlib amb el gràfic de l'ona a dalt i l'espectre de freqüències a baix)*

#### Objectius pedagògics per a l'alumne:
* [cite_start]**Instal·lació de dependències:** Aprendre a gestionar llibreries externes com `sounddevice` (gestió d'àudio) i `numpy` (matemàtiques d'alt rendiment)[cite: 241].
* [cite_start]**Gestió de fluxos de dades:** Entendre com passar dades d'una funció que "escolta" a una que "dibuixa"[cite: 242].
* [cite_start]**Interpretación visual:** Aprendre a llegir un espectrograma[cite: 243]. Per exemple:
    * [cite_start]**Silenci:** Línies planes[cite: 244].
    * [cite_start]**Cop a la taula:** Pic sobtat en l'ona blava i totes les freqüències pugen (soroll blanc)[cite: 245].
    * [cite_start]**Veu humana:** Pics dinàmics que es mouen sobretot entre 80Hz i 1000Hz[cite: 246].

#### Repte final:
[cite_start]Entre les millores que podem afegir és una línia de codi que imprimeixi: `print(f"Freqüència dominant: {np.argmax(fft_data)} Hz")`[cite: 248]. [cite_start]Proveu això amb diferents membres de la família o amics[cite: 248]. ¿Hi ha diferències notables entre home/dona/nen/nena? ¿Teniu algun instrument? [cite_start]¿Proveu diverses notes a veure com es visualitzen? [cite: 249] [cite_start]Afegir un control de volum o autoajustament perquè la gràfica no surti de la pantalla[cite: 250].

---

### Proposta 6: Transcripció automàtica (veu a text)

[cite_start]En aquest projecte, podeu crear una eina on gravar amb la veu o carregar un fitxer d'àudio, i el programa en farà la transcripció escrita automàticament, detectant fins i tot l'idioma[cite: 252].

#### 1. Com funciona Whisper?
* [cite_start]Whisper és un model d'IA basat en arquitectures anomenades Transformers[cite: 254].
* [cite_start]A diferència dels sistemes antics que es confonien amb l'accent o el soroll de fons, Whisper entén el context de la frase per decidir quina paraula s'ha dit[cite: 255].

#### 2. Programa d'exemple:
[cite_start]Per a aquest projecte cal instal·lar la llibreria oficial (requereix tenir `ffmpeg` instal·lat al sistema): `pip install openai-whisper`[cite: 257].

```python
import whisper

# 1. Carreguem el model.
# El model "tiny" o "base" són ideals per a ordinadors sense molta potència.
print("Carregant el model de llenguatge...")
model = whisper.load_model("base")

# 2. Indiquem el fitxer d'àudio que volem transcriure
# Pot ser un .mp3, .wav o fins i tot l'àudio d'un vídeo .mp4
arxiu_audio = "audio.ogg"

print(f"Transcrivint l'arxiu '{arxiu_audio}'... Això pot tardar una mica.")
resultat = model.transcribe(arxiu_audio)

# 3. Mostrem el text final i l'idioma detectat
print("\n--- TRANSCRIPCIÓ FINAL ---")
print(f"Idioma detectat: {resultat['language']}")
print(f"Text: {resultat['text']}")

# Guardamos el resultado en un archivo de texto
with open("transcripcio.txt", "w", encoding="utf-8") as f:
    f.write(resultat['text'])
```

[cite_start]Si no saps quin arxiu transcriure, en trobaràs molts a: `https://github.com/Softcatala/wikimedia-common-audio/tree/main/catalan` [cite: 275]

#### Conceptes importants:
* [cite_start]**IA Local vs Cloud:** Entendreu que no cal enviar dades a Google o OpenAI per processar veu; el vostre propi ordinador pot "pensar" si té el model instal·lat[cite: 277, 278].
* [cite_start]**Processament de fitxers:** Com llegir un àudio i generar un `.txt` com a sortida[cite: 279].
* [cite_start]**Diferents mides de models:** Podeu experimentar amb els models `tiny`, `base`, `small` o `medium` i comparar la velocitat vs la precisió[cite: 280].

#### Reptes:
* [cite_start]**Traductor simultani:** Whisper té una opció per traduir directament qualsevol idioma a l'anglès[cite: 282]. [cite_start]Podeu provar de parlar en català i que el text surti directament en anglès: `model.transcribe(arxiu_audio, task="translate")`[cite: 283].
* [cite_start]**Subtítols per a vídeos:** Podeu intentar generar un fitxer de subtítulos (`.srt`) posant les marques de temps que retorna el model[cite: 284].
* [cite_start]**De la gravació a la transcripció:** Combineu-ho amb el projecte anterior del micròfon: graveu 5 segons de veu, guardeu-los en un fitxer temporal i passeu-li-ho a Whisper automàticament[cite: 285].