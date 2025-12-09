## Introducció

En aquest annex presentarem les comandes bàsiques d'MS-DOS que cal conèixer si pretenem executar algun programa o script sota línia de comandes. Es pot considerar una guia bàsica de supervivència d'MS-DOS. L'ús de Símbol de sistema és molt similar al de Terminal de Linux o Mac, però algunes instruccions difereixen.

Fem primer una petita introducció  escrita de les comandes bàsiques i al final presentem un vídeo resum.

## Executar Símbol de sistema

El que anomenem **Símbol de sistema** és el programa **cmd**. Per executar-lo simplement l'hem de buscar i fer clic. Recordeu que per executar cmd amb permisos d'administrador cal buscar-lo, situar-se a sobre amb el ratolí i amb el botó dret seleccionar l'opció Executar com a administrador (o missatge similar segons la versió de Windows).

## On soc?

Quan executeu Símbol de sistema us apareixerà el directori on us trobeu en aquest moment, alguna cosa com aquesta (si l'usuari es diu antoni)

`C:\users\antoni>`

La lletra majúscula seguida de : és la unitat i la resta el directori. Penseu que l'estructura de directoris (o carpetes) que tindrà Símbol de sistema és exactament la mateixa que la de l'ordinador i la que podeu veure amb l'explorador d'arxius.

## Com em puc moure per l'estructura de directoris?

Si l'ordinador té més d'una unitat de disc, per canviar d'unitat només hem de fer

`D:`

Per anar a la unitat D (si és que l'ordinador té més d'un disc dur). Per tornar a la unitat C escrivim:

`C:`

Per canviar de directori farem servir la instrucció:

`cd`

Per exemple, per anar al director C:\traduccions\ escriurem

`cd C:\traduccions`

Si volem anar a un subdirectori de què ens trobem actualment, només hem de posar cd i el nom del directori. Per exemple, si traduccions té un subdirectori que es diu economia, podem posar 

`cd economia`

Si volem anar al directori immediatament superior al que ens trobem actualment, només cal que fem

`cd..`

(atenció,  entre el cd i .. no cal que hi hagi espai, però pot haver-hi)

Per saber què hi ha a un directori farem:

`dir`

que ens mostrarà tots els arxius i subdirectoris.

## Creació de directoris, còpia, esborrar directoris i arxius

Per crear un nou directori per sota de la nostra posició actual hem de fer (si volem que el directori es digui medicina)

`mkdir medicina`

Si volem esborrar un directori (que ha d'estar buit)

`rmdir medicina`

per copiar arxius farem

`copy doc1.txt copia.txt`

(on l'arxiu doc1.txt es copia a l'arxiu copia.txt)

Per esborrar un arxiu farem

`del copia.txt`

que esborra l'arxiu copia.txt

## Comodins

En MS-DOS es poden fer servir els comodins:

* \* (asterisc): que significa tot (un o més caràcters)
* ? (interrogant): que significa qualsevol caràcter

Per exemple:

`del *.*`

o

`del *`

Esborra tot el contingut del directori actual:

`copy doc?.txt C:\traduccions\medicina`

Copiarà tots els arxius que comencin per doc i tinguin un caràcter més al directori indicat.

## Estic fart/a d'escriure tant

A primera vista podem pensar que amb Símbol de sistema ens farem un fart d'escriure, però no és així, perquè tenim dues funcions que ens ajudaran molt:

* La tecla amunt repeteix la darrera instrucció (i si l'anem pitjant aniran apareixent totes les instruccions anteriors de la mateixa sessió)
* La tecla tabulador autocompleta, és a dir, escriu automàticament possibles terminacions del que hem començat a escriure. Si el que surt no és el que volem, podem anar pitjant la tecla.

## No em puc recordar de tantes instruccions

Disposem de molts tutorials i ajuts d'MS-DOS a internet, i a més des del propi Símbol de sistema podem fer:

`help`

i ens apareixerà tota l'ajuda, o bé help i la instrucció i ens donarà l'ajuda específica per aquella instrucció, per exemple:

`help dir`

## Vídeo explicatiu: execució de pantalla Símbolo de sistema

En aquest [vídeo](https://youtu.be/ZQdmffWlkGc) es pot veure com s'executa la pantalla de símbolo de sistema. També s'explica com executar-la com a administrador.

#Vídeo explicatiu: principals comandes d'MS-DOS

En aquest [vídeo](https://youtu.be/NoTQQwsMRdA) es poden veure en funcionament les principals comandes d'MS-DOS