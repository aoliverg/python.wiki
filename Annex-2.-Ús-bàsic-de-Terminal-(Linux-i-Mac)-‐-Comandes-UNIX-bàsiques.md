## Introducció

En aquest annex presentarem les comandes bàsiques de Unix que cal conèixer si pretenem executar algun programa o script sota Terminal. Es pot considerar una guia bàsica de supervivència de Unix. L'ús de Terminal de Linux o Mac és molt similar al de la pantalla de Símbolo de sistema en Windows, però algunes instruccions difereixen.

Fem primer una petita introducció  escrita de les comandes bàsiques i al final presentem un vídeo resum.

## Executar Terminal

Això dependrà de si estàs en Mac o Linux i de la distribució de Linux. Però en totes elles es diu Terminal i es pot cercar on estan totes les aplicacions.

### On soc?

Quan executeu Terminal us apareixerà alguna cosa com aquesta:

`usuari@ordinador:~$`

On usuari serà el vostre usuari i ordinador el nom que tingui la vostra màquina. Si no en té, de nom, potser surt la IP assignada a la màquina. No dona cap informació sobre el directori actual perquè estareu al directori home de l'usuari en qüestió. Després, si us moveu de directoris sí que us sortirà almenys una part del directori on us trobeu.

En qualsevol moment, si voleu saber en quin directori us trobeu, podeu fer:

`pwd`

i us dirà on us trobeu

`/home/usuari`

### Com em moc per l'estructura de directoris?

Aquí cal recordar que l'estructura d'unitats i directoris no és igual a l'estructura dels sistemes Windows. A Linux o Mac tot penja del directori arrel, que es simbolitza amb:

`/`

Els usuaris tenen permisos totals al seu directori home (on usuari és el nom de l'usuari)

`/home/usuari`

Fins i tot, si l'ordinador té més d'una unitat, estarà representada com un directori del directori arrel, fins i tot si és un USB de memòria.

Per canviar de directori farem servir la instrucció:

`cd`

Per exemple, per anar al director /home/usuari/traduccions

`cd /home/usuari/traduccions`

Si volem anar a un subdirectori del que ens trobem actualment, només hem de posar cd i el nom del directori. Per exemple, si estem al directori traduccions i traduccions té un subdirectori que es diu economia, podem posar 

`cd economia`

Si volem anar al directori immediatament superior al que ens trobem actualment, només cal que fem

`cd ..`

(atenció,  entre el cd i ..cal que hi hagi espai)

Per saber què hi ha a un directori farem:

`ls`

que ens mostrarà tots els arxius i subdirectoris.

### Creació de directoris, còpia, esborrar directoris i arxius

Per crear un nou directori per sota de la nostra posició actual hem de fer (si volem que el directori es digui medicina)

`mkdir medicina`

Si volem esborrar un directori (que ha d'estar buit)

`rmdir medicina`

per copiar arxius farem

`cp doc1.txt copia.txt`

(on l'arxiu doc1.txt es copia a l'arxiu copia.txt)

Per esborrar un arxiu farem

`rm copia.txt`

que esborra l'arxiu copia.txt

### Comodins

En Unix es poden fer servir els comodins (són els mateixos que en MS-DOS):

* \* (asterisc): que significa tot (un o més caràcters)
* ? (interrogant): que significa qualsevol caràcter

Per exemple:

`rm *.*`

o

`rm *`

Esborra tot el contingut del directori actual. Molt de compte! s'esborren de debó i no hi ha paperera de reciclatge.:

`cp doc?.txt /home/usuari/traduccions/medicina`

Copiarà tots els arxius que comencin per doc i tinguin un caràcter més al directori indicat.

### Estic fart/a d'escriure tant

A primera vista podem pensar que amb Terminal ens farem un fart d'escriure, però no és així, perquè tenim tres funcions que ens ajudaran molt:

* La tecla amunt repeteix la darrera instrucció (i si l'anem pitjant aniran apareixent totes les instruccions anteriors de la mateixa sessió)
* La tecla tabulador autocompleta, és a dir, escriu automàticament possibles terminacions del que hem començat a escriure. En Terminal autocompleta fins que pot, és a dir, fins que no hi ha més d'una opció.
* Crtl+R fa una cerca a l'historial de comandes i recupera una comanda anterior a partir d'unes poques lletres. Si hi ha diverses coincidents, fent Crtl+R va avançant entre possible comandes

### No em puc recordar de tantes instruccions

Disposem de molts tutorials i ajuts de Unix a internet (un resum d'instruccions es pot trobar [aquí](https://files.fosswire.com/2007/08/fwunixref.pdf)), i a més des del propi Terminal podem fer:

* `man` seguit  de la instrucció ens explicarà amb detall la instrucció o programa.
* `whatis` seguit  de la instrucció ens explicaràd'una manera breu la instrucció o programa
* `apropos` pot cercar instruccions i programes a partir de paraules

### Vídeos explicatius

Podeu trobar l'explicació de les instruccions bàsiques en aquest [vídeo](https://youtu.be/YkM7UOOVoeE).