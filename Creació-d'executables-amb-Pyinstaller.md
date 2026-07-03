**PyInstaller** és una de les eines més populars i eficients de l'ecosistema de Python per a convertir scripts (`.py`) en fitxers executables independents (`.exe` a Windows, `.app` a macOS o executables natius a Linux). El seu principal avantatge és que **l'usuari final no necessita tenir Python instal·lat** ni descarregar cap llibreria addicional per a executar el programa. PyInstaller s'encarrega d'empaquetar l'intèrpret de Python, el teu codi i totes les dependències (com `numpy`, `pandas` o `requests`) dins d'una sola carpeta o d'un únic fitxer.

El funcionament d'aquesta eina es basa en l'anàlisi dinàmica. Quan executes l'ordre `pyinstaller el_meu_programa.py`, l'eina rastreja el codi per a descobrir quines llibreries està important el teu script. Després, reuneix tots aquests fitxers essencials i els organitza. Per defecte, genera una carpeta `dist` que conté l'executable envoltat de les seves dependències, però ofereix l'opció molt utilitzada `--onefile`, la qual comprimeix absolutament tot en **un únic fitxer executable**, ideal per a una distribució neta i senzilla.

Tot i la seva facilitat d'ús, és important tenir en compte alguns detalls tècnics. En empaquetar l'intèrpret i les llibreries, la mida del fitxer resultant sol ser considerablement més gran que l'script original (un script de pocs kilobytes es pot convertir en un executable de 30 MB o més). A més, PyInstaller **no és un compilador creuat**; això significa que si vols un executable per a Windows, has d'executar PyInstaller en una màquina amb Windows; si el vols per a macOS, ho has de fer en un Mac.

---

### Exemple ràpid d'ús

Si vols provar-ho, les ordres bàsiques a la teva terminal són molt directes:

1. **Instal·lació:**
   ```bash
   pip install pyinstaller
   ```
2. **Crear un executable únic (sense consola de fons, ideal per a aplicacions amb interfície gràfica):**
   ```bash
   pyinstaller --onefile --noconsole el_meu_programa.py
   ```

Un cop finalitzat el procés, trobaràs el teu fitxer a punt per a compartir dins de la carpeta anomenada **`dist`** que es crearà al teu directori de treball.