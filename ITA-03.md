#

##

Rpiroadbook contiene al suo interno un host WIFI, il nome del SSID è "RpiRoadbook" e la password è "rpiroadbook"
Devi collegarti a quel SSID e poi con un browser puntare alla pagina

[http://192.168.200.1](http://192.168.200.1)

Dovrebbe apparire la seguente immagine

![Accueil](images/IT-index.jpg)

Si vedono quindi
1. Le varie modalità operative: Rallye, Zoom, Road
2. Elenco dei roadbook memorizzati
3. Menu per aggiungere/eliminare i roadbook
4. Setup dello schermo
5. Setup principale

##

SETUP PRINCIPALE
Si accede cliccando sull'icona in basso a destra dello schermo, arrivando a questa schermata:
dove si può settare
* dimensioni ruota in mm
* numero di magneti installati sulla ruota
* orientamento dello schermo (verticale/orizzontale)
* modalità di lettura note (da alto verso basso oppure opposta)
* lingua
Visto che si possono scegli differenti tipologia di comando remoto, è stata inserita la possibilità di cambiare il layout del controllo remoto.
Finita la configurazione, cliccare su SALVA e riavviare il sistema operativo
Nella barra inferiore si notano:
* Menu HOME
* Settaggio schermo
* Settaggio orologio
* Settaggio WIFI
* Aggiornamento Firmware
* Reset
![Configuration](images/EN-setup.jpg)


##


IMPOSTAZIONI SCHERMO
Si possono impostare fino a 4 differenti schermate, in ognuna di queste è possibile impostare i parametri che si desidera visualizzare (WIDGET). Se impostato in ORIZZONTALE, le linee visualizzabili sono 6. Se impostato in VERTICALE, le linee sono 4

![Screen customization](images/IT-screens.jpg)

Le possibili selezioni di widget sono riportate qui sotto:
* Time
* Total distance
* Speed
* Trip 1
* Trip 2
* Average Speed 1
* Average Speed 2
* Max Speed 1
* Max Speed 2
* Chrono Watch 1
* Chrono Watch 2
* Countdown
* Empty Line
Oltre alla scelta del widget, si può anche impostare la modalità GIORNO/NOTTE, fare l'anteprima della schermata per vedere il risultato finale. Puoi impostare in questo modo tutte e 4 le schermate, salvare e riavviare per rendere effettive le modifiche
##

IMPOSTAZIONI DATA/ORA
Nelle impostazioni dell'orologio, si lavora sul menu a tendina dedicato. Attenzione, il sistema funziona "sfasato" di circa 5s dovuti al caricamento dell'orario scelto, quindi se dovesse essere sincronizzato con un timer ufficiale della direzione gare bisogna tenere conto di questo ritardo di 5s.
![Date and Time](images/IT-date.jpg)


##

CONFIGURAZIONE WIFI
Per impostare il nome SSID e la relativa password. Dopo aver impostato i valori, il sistema va riavviato per renderli effettivi.

![Wifi settings](images/IT-wifi.jpg)


##

AGGIORNAMENTO FIRMWARE
Il sistema può ricevere degli aggiornamenti. Attenzione se si dovesse usare un file corrotto, l'apparecchio viene bloccato, in questo caso bisogna ripristinare il sistema operativo originario sulla SD e ciò comporta la perdita dei dati memorizzati sulla scheda SD.
Per aggiornare il firmware bisogna cliccare sul pulsante per scegliere il firmware e lanciare l'aggiornamento. Terminato il caricamento del nuovo firmware bisogna riavviare il dispositivo.
Si dovrebbe quindi vedere questa schermata

![Firmware Update](images/IT-firmware-upload.jpg)

Durante questa operazione non bisogna assolutamente togliere la alimentazione al sistema, altrimenti si corrompe il sistema operativo che andrà ripristinato

Terminato l'aggiornamento si dovrebbe vedere la seguente schermata


![Firmware detected](images/FR-firmware-update.jpg)

Per rendere operativo l'aggiornamento bisogna infine riavviare

![Firmware update done](images/FR-firmware-done.jpg)

FACTORY RESET
Cliccando su reset, si impostano i settggi di fabbrica ovvero:
* dimensioni ruota 1864mm
* un magnete sulla ruota
* modalità schermo orizzontale
* sequenza pulsantiera remota: L/OK/R & Up/Down
* lingua Francese
* Settaggio wifi: rpiroadbook/rpiroadbook
Roadbook e note vengono mantenute
Per avviare il reset devi premere il pulsante di conferma
##
