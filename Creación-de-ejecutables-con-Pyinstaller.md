**PyInstaller** es una de las herramientas más populares y eficientes en el ecosistema de Python para convertir scripts (`.py`) en archivos ejecutables independientes (`.exe` en Windows, `.app` en macOS o ejecutables nativos en Linux). Su principal ventaja es que **el usuario final no necesita tener Python instalado** ni descargar ninguna librería adicional para ejecutar el programa. PyInstaller se encarga de empaquetar el intérprete de Python, tu código y todas las dependencias (como `numpy`, `pandas` o `requests`) dentro de una sola carpeta o un único archivo.

El funcionamiento de esta herramienta se basa en el análisis dinámico. Cuando ejecutas el comando `pyinstaller mi_programa.py`, la herramienta rastrea el código para descubrir qué librerías está importando tu script. Luego, reúne todos estos archivos esenciales y los organiza. Por defecto, genera una carpeta `dist` que contiene el ejecutable rodeado de sus dependencias, pero ofrece la opción muy utilizada `--onefile`, la cual comprime absolutamente todo en **un único archivo ejecutable**, ideal para una distribución limpia y sencilla.

A pesar de su facilidad de uso, es importante tener en cuenta algunos detalles técnicos. Al empaquetar el intérprete y las librerías, el tamaño del archivo resultante suele ser considerablemente mayor que el script original (un script de pocos kilobytes puede convertirse en un ejecutable de 30 MB o más). Además, PyInstaller **no es un compilador cruzado**; esto significa que si deseas un ejecutable para Windows, debes correr PyInstaller en una máquina con Windows; si lo quieres para macOS, debes hacerlo en un Mac.

---

### 💡 Ejemplo rápido de uso

Si quieres probarlo, los comandos básicos en tu terminal son muy directos:

1. **Instalación:**
   ```bash
   pip install pyinstaller
   ```
2. **Crear un ejecutable único (sin consola de fondo, ideal para apps con interfaz gráfica):**
   ```bash
   pyinstaller --onefile --noconsole mi_programa.py
   ```

Una vez finalizado el proceso, encontrarás tu archivo listo para compartir dentro de la carpeta llamada **`dist`** que se creará en tu directorio de trabajo.