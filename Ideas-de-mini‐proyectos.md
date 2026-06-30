# Lista de posibles proyectos

### Propuesta 1. Modelos de creación de imágenes

En la asignatura hemos trabajado con algunos modelos de generación de texto y traducción, pero algunos modelos son capaces de generar imágenes. Algunos de estos modelos son de tamaño pequeño y pueden funcionar en ordenadores incluso sin GPU.

En este proyecto os propongo explorar las posibilidades de creación de imágenes con diferentes modelos locales que podáis encontrar en HuggingFace. A partir del pequeño programa de prueba que os proporciono, podéis explorar otros modelos, analizar los sesgos en la generación de imágenes, explorar *prompts* para mejorar la calidad de las imágenes, etc.

En este fragmento de código se controla la seguridad en la creación de imágenes, para evitar la generación de imágenes poco adecuadas. Ahora mismo está en `None`, así que puede generar cualquier tipo de imagen. Podéis explorar cómo activar el control de imágenes y analizar cómo funciona, si genera falsos positivos, etc.

No olvides instalar los requisitos:

```
torch
difussers
transformers
accelerate
peft
```

```python
pipe.safety_checker = None
pipe.feature_extractor = None
```

A partir del ejemplo también podéis hacer un pequeño programa con interfaz visual.

#### Programa de ejemplo (generadorImagenes.py):

```python
import torch
from diffusers import LCMScheduler, AutoPipelineForText2Image

model_id = "Lykon/dreamshaper-7"
adapter_id = "latent-consistency/lcm-lora-sdv1-5"

pipe = AutoPipelineForText2Image.from_pretrained(model_id, torch_dtype=torch.float16, variant="fp16")
pipe.scheduler = LCMScheduler.from_config(pipe.scheduler.config)

pipe.to("cpu") #si no tienes GPU
#pipe.to("cuda") #si tinenes GPU
#pipe.to("mps") #para Mac con procesadores M

pipe.safety_checker = None
pipe.feature_extractor = None

# Cargar y fusionar lcm lora
pipe.load_lora_weights(adapter_id)
pipe.fuse_lora()

prompt = "An image of a sunset over the sea."

# Desactivar guidance_scale pasando 0
image = pipe(prompt=prompt, num_inference_steps=4, guidance_scale=0).images[0]

# --- AQUÍ TIENES LA LÍNEA PARA GUARDAR ---
image.save("imagen.png")

print("Imagen generada y guardada correctamente")
```

Este programa generaría una imagen parecida a esta:

<img width="254" height="254" alt="image" src="https://github.com/user-attachments/assets/18d86b85-3de4-440c-a797-d8e071ad6ada" />


---

### Propuesta 2: Análisis de sentimiento

En este proyecto, se utilizarán modelos de IA para identificar si un texto (un tuit, una reseña de una película o un comentario de YouTube) expresa una opinión positiva, negativa o neutra.

#### Objetivo del proyecto
Podéis explorar cómo las máquinas "entienden" las emociones humanas. Podéis analizar sesgos (por ejemplo, si el modelo se equivoca con el sarcasmo), comparar cómo funciona el modelo en catalán o castellano vs. inglés, o crear una herramienta que analice un archivo entero de comentarios y haga un gráfico resumen.

#### Programa de ejemplo:
Este código utiliza la librería `transformers` de HuggingFace, que es el estándar actual de la industria (analisisSentimientos.py). No olvides instalar los prerequisitos:

```
transformers
torch
```

```python
from transformers import pipeline

# Cargamos un modelo preparado para el análisis de sentimientos
# Este modelo en concreto es multilingüe (funciona en catalán, castellano, inglés...)
classifier = pipeline("sentiment-analysis", model="lxyuan/distilbert-base-multilingual-cased-sentiments-student")

# Textos de prueba
textos = [
    "¡Esta clase de Python es la mejor del mundo!",
    "No me ha gustado nada la comida de este restaurante.",
    "Hoy hace un día normal, ni frío ni calor."
]

print("--- Resultados del análisis ---")

for t in textos:
    resultado = classifier(t)[0]
    label = resultado['label']
    score = resultado['score']

    print(f"Texto: {t}")
    print(f"Sentimiento: {label} (Confianza: {score:.2f})")
    print("-" * 30)
```

#### Retos:
* **Sarcasmo:** Probad una frase como *"Me encanta que se me haya estropeado el coche justo hoy"*. ¿El modelo lo detecta correctamente?
* **Análisis de datos:** En lugar de una lista manual, haced que el programa lea un archivo `.txt` o `.csv` con muchas frases y calcule el porcentaje de positividad general.
* **Interfaz gráfica:** Utilizad una librería como `Gradio` o `Tkinter` para que el usuario pueda escribir el texto en una caja y ver un icono (😊 o 😡) según el resultado.

---

### Propuesta 3: Un noticiario meteorológico propio

En este proyecto, podéis crear una herramienta que conecta Python con el mundo real. Podéis hacer un programa que no solo diga qué tiempo hace ahora mismo, sino que procese datos futuros para dar consejos o generar informes semanales.

#### Objetivo del proyecto
Aprender a trabajar con APIs (cómo pedir datos a internet), gestionar el formato JSON (cómo se transmite la información) y utilizar bucles y objetos de fecha para organizar la información.

#### Programa de ejemplo:
Este script busca una ciudad, muestra la temperatura actual y después imprime la previsión de los próximos 7 días (prediccionMeteorologica.py).

Los prerequisitos son:

```
requests
```

```python
import requests
from datetime import datetime

def informacion_meteorologica(ciudad):
    # 1. GEOLOCALIZACIÓN: Convertimos el nombre de la ciudad en coordenadas
    # S'han eliminat els claudàtors i enllaços duplicats del Markdown
    url_geo = f"https://geocoding-api.open-meteo.com/v1/search?name={ciudad}&count=1&language=es"
    geo_res = requests.get(url_geo).json()

    if not geo_res.get('results'):
        return "No se ha encontrado la ciudad."

    lat = geo_res['results'][0]['latitude']
    lon = geo_res['results'][0]['longitude']
    nom = geo_res['results'][0]['name']

    # 2. CONSULTA DEL TIEMPO: Actual y previsión de 7 días
    url_tiempo = f"https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current_weather=true&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=auto"
    res = requests.get(url_tiempo).json()

    # Datos actuales
    actual = res['current_weather']
    print(f"\n--- EL TIEMPO EN {nom.upper()} AHORA MISMO ---")
    print(f"Temperatura: {actual['temperature']}°C")
    print(f"Viento: {actual['windspeed']} km/h")

    # Datos semanales (Previsión)
    prevision = res['daily']
    print(f"\n--- PREVISIÓN PARA LOS PRÓXIMOS DÍAS ---")

    for i in range(len(prevision['time'])):
        # Formateamos la fecha para que sea legible
        data_obj = datetime.strptime(prevision['time'][i], "%Y-%m-%d")
        data_text = data_obj.strftime("%d/%m (%A)")

        t_max = prevision['temperature_2m_max'][i]
        t_min = prevision['temperature_2m_min'][i]
        lluvia = prevision['precipitation_probability_max'][i]

        # Añadimos un pequeño icono según la lluvia
        icono = "☔" if lluvia > 50 else "☀️"

        print(f"{data_text}: {t_min}°C a {t_max}°C | Lluvia: {lluvia}% {icono}")

# Ejecución
ciudad_usuario = input("Escribe el nombre de una ciudad: ")
informacion_meteorologica(ciudad_usuario)
```

#### Conceptos que se trabajan:
* **Consumo de APIs:** Cómo utilizar la librería `requests` para traer datos externos a su código.
* **Estructuras de datos complejas:** La API devuelve un diccionario que contiene listas. El alumno debe aprender a navegar por `datos['daily']['temperature_2m_max'][0]`.
* **Gestión de fechas con `datetime`:** Entender que el formato del ordenador (`2024-05-20`) se puede transformar en un formato humano (`20/05 Lunes`).
* **Lógica Condicional:** Crear alertas basadas en datos (si la lluvia es > 50%, poner el icono del paraguas).

#### Retos:
* **Exportar a CSV:** En lugar de imprimirlo, guardar la previsión en un archivo `.csv` que se pueda abrir con Excel.
* **Selector de idiomas:** Hacer que el usuario pueda elegir si quiere recibir el informe en catalán, castellano o inglés.
* **Recomendador de ropa:** Crear una función que, según la temperatura de mañana, te diga: *"Coge abrigo"*, *"Lleva camiseta de manga corta"* o *"No olvides el paraguas"*.
* **Interfaz gráfica**.

---

### Propuesta 4. Manipulación de archivos PDF

En este proyecto, podéis crear un script capaz de realizar operaciones de "cirugía" documental. Utilizaremos la librería `PyPDF2` (es necesario instalarla con `pip install PyPDF2`).

#### Programa de ejemplo:
Este código contiene dos funciones muy potentes que trabajan con la noción de "lectura, selección y escritura". (manipularPDFs.ñy)

No olvides instalar `PyPDF2`.

```python
from PyPDF2 import PdfReader, PdfWriter

def insertar_pdf_en_medio(original, para_insertar, posicion_insercion):
    """Inserta todo el contenido de un PDF dentro de otro en una posición específica."""
    reader_orig = PdfReader(original)
    reader_ins = PdfReader(para_insertar)
    writer = PdfWriter()

    # 1. Copiamos las páginas del original hasta la posición de inserción
    for i in range(posicion_insercion):
        writer.add_page(reader_orig.pages[i])

    # 2. Insertamos TODAS las páginas del segundo PDF
    for page in reader_ins.pages:
        writer.add_page(page)

    # 3. Copiamos el resto de páginas del original
    for i in range(posicion_insercion, len(reader_orig.pages)):
        writer.add_page(reader_orig.pages[i])

    with open("pdf_combinado.pdf", "wb") as f:
        writer.write(f)
    print("¡PDF insertado correctamente!")

def sustituir_pagina(original, para_sustituir, num_pagina_a_cambiar):
    """Sustituye una página concreta del original por la primera página de otro PDF."""
    reader_orig = PdfReader(original)
    reader_sub = PdfReader(para_sustituir)
    writer = PdfWriter()

    for i in range(len(reader_orig.pages)):
        if i == num_pagina_a_cambiar:
            # En lugar de la página original, ponemos la primera del nuevo archivo
            writer.add_page(reader_sub.pages[0])
        else:
            writer.add_page(reader_orig.pages[i])

    with open("pdf_sustituido.pdf", "wb") as f:
        writer.write(f)
    print(f"¡Página {num_pagina_a_cambiar} sustituida con éxito!")

# --- EJEMPLOS DE USO ---
# insertar_pdf_en_medio("trabajo_final.pdf", "anexos.pdf", 5)
# sustituir_pagina("factura_vieja.pdf", "correccion.pdf", 0)
```

#### Conceptos interesantes a tener en cuenta:
* **Lógica de flujo:** Debéis visualizar que crear un PDF nuevo es como "ir metiendo hojas en una carpeta vacía" (`writer`). El orden en el que hacéis los `add_page` es vital.
* **El error del índice:** ¿Qué pasa si el usuario quiere insertar un PDF en la página 10, pero el documento original solo tiene 5? Hacer un control de errores con `if/else` o `try/except` es un buen ejercicio.
* **Modularidad:** En lugar de tener un código que lo hace todo seguido, aprenden a crear funciones independientes que pueden reutilizar.

#### Retos:
* **Interfaz de menú:** Podéis hacer un pequeño menú por consola:
    1. Unir PDFs
    2. Sustituir una página
    3. Salir
* **Añadir marcadores**.
* **Interfaz gráfica visual**.

---

### Proyecto 5: Analizador de sonido en tiempo real

Este proyecto consiste en crear un osciloscopio (para ver la onda) y un analizador de espectro (para ver las frecuencias) que funcionan en directo utilizando el micrófono del ordenador.

#### 1. ¿Cómo entiende Python el sonido?
* El sonido que llega al micrófono es una onda analógica.
* La tarjeta de sonido la convierte en una lista de números (muestras).
* **Sample Rate (FS):** Hemos definido 44.100 Hz. Esto significa que Python "escucha" 44.100 números cada segundo.
* **Bloques de datos:** En lugar de procesar los números de uno en uno (que sería muy lento), los agrupamos en paquetes de 1.024 muestras.

#### 2. El concepto de "Callback" (Programación reactiva)
Este programa no funciona de arriba a abajo como los habituales. Utiliza una función llamada `callback`. Mientras el programa principal dibuja los gráficos, el micrófono está "en segundo plano". Cada vez que el micrófono tiene 1.024 números nuevos, llama a la función `audio_callback` y le dice: *"Ey, aquí tienes datos nuevos, haz con ellos lo que quieras"*.

#### 3. La magia de la FFT (Transformada de Fourier)
Esta es la parte más potente del proyecto. La onda (el gráfico azul) nos dice cómo de fuerte es el sonido, pero no qué notas hay. La FFT (*Fast Fourier Transform*) es un algoritmo matemático que coge la onda y nos dice qué parte es grave (bajos) y qué parte es aguda (altos). Gracias a `numpy.fft`, podemos descomponer el sonido en milisegundos. Si haces un silbido muy agudo, verás cómo aparece una "montaña" a la derecha del gráfico rosa.

#### 4. Animación en directo con Matplotlib
Normalmente, los gráficos de Python son estáticos. Aquí utilizamos `FuncAnimation`: esta función redibuja la ventana unas 30 veces por segundo. Es la misma lógica que utiliza un videojuego o una película para crear la sensación de movimiento fluido.

#### Programa de ejemplo:

```python
import sounddevice as sd
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

# --- CONFIGURACIÓN ---
FS = 44100  # Frecuencia de muestreo (estandard de CD)
MIDA_BLOC = 1024  # Cuántas muestras analizamos cada vez
DURADA_FINESTRA = 200  # Cuántos datos mostramos en el gráfico de la onda

# Creamos la figura con dos gráficos (Onda y Espectro)
fig, (ax_ona, ax_freq) = plt.subplots(2, 1, figsize=(10, 7))

# Configuramos el gráfico de la onda
x_ona = np.arange(0, MIDA_BLOC)
line_ona, = ax_ona.plot(x_ona, np.zeros(MIDA_BLOC), color='cyan')
ax_ona.set_ylim(-0.1, 0.1) # Sensibilidad del micrófono
ax_ona.set_title("Señal del Micrófono (Onda)")
ax_ona.axis('off')

# Configuramos el gráfico del espectro
x_freq = np.linspace(0, FS/2, MIDA_BLOC//2)
line_freq, = ax_freq.plot(x_freq, np.zeros(MIDA_BLOC//2), color='magenta')
ax_freq.set_xlim(0, 4000)  # Hasta 4kHz (donde se concentra la voz humana)
ax_freq.set_ylim(0, 1)
ax_freq.set_title("Análisis de Frecuencias (Espectro)")

# Variable para guardar los datos que llegan
datos_audio = np.zeros(MIDA_BLOC)

def audio_callback(indata, frames, time, status):
    """Esta función se ejecuta cada vez que el micrófono tiene datos nuevos."""
    global datos_audio
    # Cogemos solo el primer canal (mono)
    datos_audio = indata[:, 0]

def actualizar_grafico(frame):
    """Actualiza las líneas del gráfico con los datos actuales."""
    # 1. Actualizar Onda
    line_ona.set_ydata(datos_audio)

    # 2. Calcular FFT (Espectro)
    fft_data = np.abs(np.fft.fft(datos_audio))[:MIDA_BLOC//2]
    line_freq.set_ydata(fft_data)

    # 3. Dibujar una barra de volumen en la consola (opcional)
    volumen = np.linalg.norm(datos_audio) * 10
    print(f"Volumen: {'█' * int(volumen)}", end='\r')

    return line_ona, line_freq

# Iniciamos la entrada de sonido
stream = sd.InputStream(channels=1, samplerate=FS, callback=audio_callback, blocksize=MIDA_BLOC)

with stream:
    # Animación de Matplotlib para refrescar la pantalla
    ani = FuncAnimation(fig, actualizar_grafico, interval=30, blit=True)
    plt.tight_layout()
    plt.show()
```

En la pantalla aparece una ventana como esta:

<img width="1068" height="832" alt="image" src="https://github.com/user-attachments/assets/008145e6-270d-400c-b016-2fa46f0966b5" />


#### Objetivos pedagógicos para el alumno:
* **Instalación de dependencias:** Aprender a gestionar librerías externas como `sounddevice` (gestión de audio) y `numpy` (matemáticas de alto rendimiento).
* **Gestión de flujos de datos:** Entender cómo pasar datos de una función que "escucha" a una que "dibuja".
* **Interpretación visual:** Aprender a leer un espectrograma. Por ejemplo:
    * **Silencio:** Líneas planas.
    * **Golpe en la mesa:** Pico repentino en la onda azul y todas las frecuencias suben (ruido blanco).
    * **Voz humana:** Picos dinámicos que se mueven sobre todo entre 80Hz y 1000Hz.

#### Reto final:
Entre las mejoras que podemos añadir está una línea de código que imprima: `print(f"Frecuencia dominante: {np.argmax(fft_data)} Hz")`. Probad esto con diferentes miembros de la familia o amigos. ¿Hay diferencias notables entre hombre/mujer/niño/niña? ¿Tenéis algún instrumento? ¿Probad varias notas a ver cómo se visualizan? También podéis añadir un control de volumen o autoajuste para que la gráfica no se salga de la pantalla.

---

### Propuesta 6: Transcripción automática (voz a texto)

En este proyecto, podéis crear una herramienta donde grabar con la voz o cargar un archivo de audio, y el programa realizará la transcripción escrita automáticamente, detectando incluso el idioma.

#### 1. ¿Cómo funciona Whisper?
* Whisper es un modelo de IA basado en arquitecturas llamadas Transformers.
* A diferencia de los sistemas antiguos que se confundían con el acento o el ruido de fondo, Whisper entiende el contexto de la frase para decidir qué palabra se ha dicho.

#### 2. Programa de ejemplo:
Para este proyecto es necesario instalar la librería oficial (requiere tener `ffmpeg` instalado en el sistema): `pip install openai-whisper`.

No olvides instalar `openai-whisper`.

```python
import whisper

# 1. Cargamos el modelo.
# El modelo "tiny" o "base" son ideales para ordenadores sin mucha potencia.
print("Cargando el modelo de lenguaje...")
model = whisper.load_model("base")

# 2. Indicamos el archivo de audio que queremos transcribir
# Puede ser un .mp3, .wav o incluso el audio de un vídeo .mp4
archivo_audio = "audio.ogg"

print(f"Transcribiendo el archivo '{archivo_audio}'... Esto puede tardar un poco.")
resultado = model.transcribe(archivo_audio)

# 3. Mostramos el texto final y el idioma detectado
print("\n--- TRANSCRIPCIÓN FINAL ---")
print(f"Idioma detectado: {resultado['language']}")
print(f"Texto: {resultado['text']}")

# Guardamos el resultado en un archivo de texto
with open("transcripcion.txt", "w", encoding="utf-8") as f:
    f.write(resultado['text'])
```

### Solución al error de certificación SSL `[SSL: CERTIFICATE_VERIFY_FAILED]`

Este error ocurre porque la librería `whisper` intenta conectarse de manera segura a los servidores de OpenAI mediante protocolo HTTPS para descargar los archivos del modelo (como el modelo `"base"`). Si el entorno de Python de tu sistema operativo no tiene acceso a una lista actualizada de entidades certificadoras de confianza, bloqueará la descarga por seguridad.

A continuación tienes los pasos para resolverlo en **Windows**, **Mac** y **Linux**, además de una **solución universal** integrada directamente en el código.

---

## 🍏 Solución en macOS

Si instalas Python en Mac utilizando el paquete oficial `.pkg` de su página web, los certificados de seguridad del sistema no se instalan por defecto de manera automática para evitar conflictos de permisos.

### Método directo:
1. Abre la **Terminal** de tu Mac.
2. Ejecuta el comando correspondiente a tu versión de Python (en tu caso, la 3.12):
   ```bash
   /Applications/Python\ 3.12/Install\ Certificates.command
   ```
   *Esto abrirá una pequeña ventana de comandos en segundo plano que descargará el paquete de certificados necesarios (`certifi`) y configurará los enlaces automáticamente.*

---

### Solución en Windows

En Windows, este problema suele darse de forma habitual si estás detrás de un cortafuegos (firewall), una VPN o un antivirus corporativo que inspecciona y filtra el tráfico de red cifrado.

### Opción 1: Actualizar `certifi` mediante Pip
Con tu entorno virtual activo en la consola (PowerShell o CMD), fuerza la actualización de la librería de Python encargada de la gestión de certificados de confianza:
```cmd
python -m pip install --upgrade certifi
```

### Opción 2: Configuración del Antivirus
Si utilizas suites de seguridad como Kaspersky, Avast, AVG o Windows Defender con protección de red estricta, intenta desactivar temporalmente el "Análisis de conexiones cifradas / HTTPS" o añade una exclusión para Python en tu configuración. Si esto no es viable, recurre a la **Solución Universal**.

---

### Solución en Linux (Ubuntu / Debian / Fedora)

En los entornos Linux, Python no gestiona sus propios certificados independientes, sino que delega la confianza en el almacén central de certificados del propio sistema operativo. Si experimentas este error, significa que los paquetes de seguridad de tu distribución necesitan actualizarse.

### En distribuciones basadas en Debian/Ubuntu:
Abre tu terminal y reinstala el paquete de certificados raíz utilizando el gestor `apt`:
```bash
sudo apt-get update
sudo apt-get install --reinstall ca-certificates
```

### En distribuciones basadas en Fedora/RHEL:
```bash
sudo dnf reinstall ca-certificates
```

---

### Solución Universal (Válida para cualquier Sistema Operativo)

Si estás compartiendo este código con alumnos que utilizan ordenadores diferentes (donde no puedes controlar sus permisos de administrador), o si las soluciones de red del sistema operativo fallan debido a restricciones de la red local, puedes **desactivar la verificación de certificados directamente desde el script**.

Solo debes añadir las siguientes líneas de código justo al principio de tu archivo `transcripcionAudio.py`:

```python
import ssl
import urllib.request

# Desactivar de forma global la verificación de certificados SSL de urllib
ssl._create_default_https_context = ssl._create_unverified_context

# --- AQUÍ EN ADELANTE SIGUE TU CÓDIGO ORIGINAL ---
import whisper

print("Cargando el modelo de lenguaje...")
model = whisper.load_model("base")

# ... resto del script
```

> **Consejo pedagógico:** Esta solución modificando el entorno contextual de `urllib` es la más recomendada en talleres prácticos o aulas de docencia, ya que garantiza que el script de los alumnos funcione inmediatamente sin tener que solucionar problemas de configuración de red individuales en cada equipo.

Si no sabes qué archivo transcribir, encontrarás muchos en: `https://commons.wikimedia.org/wiki/Category:Audio_files_in_Spanish`

#### Conceptos importantes:
* **IA Local vs Cloud:** Entenderéis que no es necesario enviar datos a Google o OpenAI para procesar voz; vuestro propio ordenador puede "pensar" si tiene el modelo instalado.
* **Procesamiento de archivos:** Cómo leer un audio y generar un `.txt` como salida.
* **Diferentes tamaños de modelos:** Podéis experimentar con los modelos `tiny`, `base`, `small` o `medium` y comparar la velocidad vs la precisión.

#### Retos:
* **Traductor simultáneo:** Whisper tiene una opción para traducir directamente cualquier idioma al inglés. Podéis probar a hablar en castellano (o catalán) y que el texto salga directamente en inglés: `model.transcribe(archivo_audio, task="translate")`.
* **Subtítulos para vídeos:** Podéis intentar generar un archivo de subtítulos (`.srt`) poniendo las marcas de tiempo que devuelve el modelo.
* **De la grabación a la transcripción:** Combinadlo con el proyecto anterior del micrófono: grabad 5 segundos de voz, guardadlos en un archivo temporal y pasádselo a Whisper automáticamente.