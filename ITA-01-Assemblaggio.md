# Come assemblare RpiRoadbook


## I componenti: per assemblare servono questi componenti



1.	Raspberry Pi Zero WH, versione wifi dotato di GPIO adapter 2x20 pins già saldato
 [[/images/raspberry-pi-zero-wh.jpg|Raspberry Pi Zero WH]]

Oppure un  raspberry PI zero W con la piedinatura GPIO adapter 2x20 pins da saldare successivamente
[[/images/raspberry-pi-zero-w.jpg|Raspberry Pi Zero W]][[/images/adaptateur-gpio-2x20-male-pour-pi-zero.jpg|connecteurs à souder]]

 
2.	Una scheda Adafruit Perma Proto Bonnet, dove saldare le resistenze ed i cavi. Il vantaggio della scheda è che permette una rapida separazione dal modulo Raspeberry senza dover dissaldare. Una piccola spesa che ne vale la pena
[[/images/Protobonnet01.jpg|protobonnet]][[/images/Protobonnet02.jpg|protobonnet]][[/images/Protobonnet03.jpg|protobonnet]]

Sulla scheda Proto Bonnet si notano tracce a doppio_lato, questo facilita l'accesso al GPIO. Osservando la prima foto dall'alto si vedono due file parallele da 20 pin cadauna, piu' sotto i pin speciali (partendo da sx verso dx abbiamo SDA, SCL, TXD, RXD, GPIO4, GPIO17, GPIO18 etc). Piu' sotto in posizione centrale ci sono 3 righe da 19 pin interconnessi dove collegare le resistenze, i pulsanti etc. 
Sotto troviamo la riga dei 
* PIN +5V: contando da sx, i pin che vanno dal IV al XI (totale 8 PIN) sono 5V,
* PIN +3V: contando dalla posizione XII alla posizione XXIV (totale 13PIN) abbiamo i PIN +3V
Sotto abbiamo la riga dei GROUND PIN, totale 21 PIN
Le righe sottostanti dei PIN non sono necessarie al progetto
N.B: le due facce della scheda possono essere usate indistintamente, quindi le saldature possono essere fatte sul lato a piacere perché appunto i fori sono intercomunicanti


3. Sono necessarie 6 resistenze 10kOhms (4 bande brown / black / orange / gold, oppure 5 bande brown / black / black / red / gold). Una resistenza verrà usata per il segnale sensore ruota (tripmeter) , le altre 5 resistenze saranno usate per la pulsantiera
[[/images/resistances-traversantes-025w-10k.jpg|Résistances]]

4. DS3231 RTC clock (che ha una precisione migliore del DS1307)
[[/images/ds3231_0.jpg|Horloge DS3231]][[/images/ds3231_1.jpg|Horloge DS3231]]

5. Una striscia di 5-pin maschio per collegare DS3231 alla scheda protobonnet: se non li avevate basta accorciare una striscia da 20 PIN
[[/images/adaptateur-gpio-1x20-male.jpg]]
 
6. Un riduttore di tensione DC, 12V-5V 3A. Rosso = 12V input, GIALLO = 5V output, NERO = ground.

[[/images/DC-DC_converter.jpg|DC-DC Converter]]

7. Cavi di vari colori, tipo 24AWG, necessari per i vari collegamenti
[[/images/fil_24awg.jpg|fil]]

8. Connettori a tenuta stagna per il comando remoto e per il sensore ruota: ne esistono di tanti tipi, con prezzo variabile, quindi a vostra scelta. Personalmente ho usato JWPF 2 and 4-poli JSTs per il sensore ruota e per il comando remoto Trailtech

[[/images/JST_JWPF_2p.jpg|JSP 2 pôles]][[/images/JST_JWPF_4p.jpg|JSP 4 pôles]]

Altrimenti si possono usare i Superseal, molto robusti ed economici per l'alimentazione ed il comando remoto

[[/images/superseal_2p.jpg| Superseal 2 pôles]][[/images/superseal_2p_M.jpg| Superseal 2 pôles]]
[[/images/superseal_3p.jpg| Superseal 3 pôles]][[/images/superseal_3p_m.jpg| Superseal 3 pôles]]

Sono anche dispobili dei connettori stagni per le strisce LEd con numero poli da 2 a 5

[[/images/DC_Led_5pins.jpg|DC Led 5 pins]]


9. Controllo remoto del movimento note Roadbook e per la gestione del tripmeter:
Movimento UP/DOWN delle note, ho usato un interruttore a leva APEM 637H a 3 posizioni MOMENTARY|OFF|MOMENTARY

[[/images/APEM_637H.jpg|APEM 637H]]

Modifica del Kilometraggio note: correzioni , reset etc: ho usato un comando remoto Trailtech a 3 pulsanti

[[/images/trailtech_remote.jpg|Trailtech Remote]]

Oppure sono disponibili dei comandi a basso costo cinesi, seppure di qualità discreta.
N.B: in questo genere di comandi remoti non tutti i pulsanti sono MOMENTARY , alcuni pulsanti sono del tipo ON/OFF (che non va bene per il ns. uso). Quindi bisogna sostutuire i pulsanti ON/OFF con il tipo MOMENTARY

[[/images/five_button_remote.jpg| Télécommande chinoise]]



10. Sensore ruota (tripmeter), è possibile usare numerosi diversi sensori: Trailtech, Koso, addirittura il sensore a filo per biciclette della Decathlon, importante è che ovviamente siano certificati waterproof. Bisogna posizionare un magnete al neodimio ed il sensore rispettando le distanze necessarie a captare il segnale
[[/images/capteur_trailtech.jpg| Capteur Trailtech]]
[[/images/capteur-de-vitesse-d-origine-koso.jpg|Capteur Koso]]
[[/images/compteur_decathlon.jpg|Capteur Décathlon]]
 
11. Schermo: dimensioni 7" modello New Haven (Réf NHD-7.0-HDMI-N-RSXN-CTU), collegamento sulla porta HDMI con funzionalità touch (che forse nella versione finale non sarà necessaria)
[[/images/nhd_7_0_hdmi_n_rsxv_ctu_SPL.jpg|New Haven]]

Per il prototipo è stato usato un monitor Adafruit backpack 7inch touchscreen

[[/images/adafruit_tft.jpg|Ecran Adafruit]]

12.Cavo per collegamento video HDMI: cavo inclinato a 90° HDMI ad una estremità e dritto mini_HDMI sull'altra estremità (C1-A2)

[[/images/Mini-HDMI.jpg|Cable HDMI]][[/images/Mini-HDMI-Micro-HDMI-4Kx2K-60Hz-C-ble-5-10-15-20-30-50-80-100 (1).jpg|Connecteurs HDMI]]

13. Cavo per alimentare il monitor New Haven col connettore JACK

[[/images/2-pi-ces-DC-pointe-prise-d-alimentation-connecteur-Jack-5-5x2-1mm-m-le-c.jpg|DC Jack 5.5x2.1]]

Cavo per alimentare  il monitor Adafruit : cavo micro USB + cavo (corto) OTG micro USB

[[/images/micro-usb_coude.jpg|Micro usb coudé]]
[[/images/microusb-otg.jpg|Micro USB OTG]]

14. Strumenti necessari alla saldatura, stagno e pazienza

SALDATURA 
##
Se hai acquistato un Pzero senza connettore GPIO, per prima cosa devi saldare il connettore.
Poi si passa alla saldature sulla Protobonnet: non saldare, come ho fatto io la prima volta, il connettore femmina della Protobonnet, ma prima assembla gli altri componenti e per ultimo la connessione tra Protobonnet e Raspberry
Poi si passa al collegamento del sensore ruota: N.B : qualunque ingresso GPIO del Raspberry Pi va collegato in modalità PULL UP

[[/images/pullup.png|Montage pull-up]]
 
Quindi la resistenza va posizionata tra il cavo sensore ruota e la porta GPIO 17
[[/images/01-Capteur_roue.png| Montage Capteur de roue]]

Assemblaggio e precauzioni sulle dimensioni del manufatto finale e temperature operative:
Ho posizionato la resistenza in verticale sulla Protobonnet, in modo che stia al centro del sandwich tra raspberry e protobonnet. Inoltre l'ho posizionata a dx lontana dal microprocessore che scalda, quindi i cavi li ho inseriti all'interno del sandwich, saldandoli dal sopra, guadagnando spazio in altezza del manufatto finale
[[/images/02-Bouton.png| 1er bouton]]

Anche tutti i cavi provenienti dalle pulsantiere, vanno collegati con la resistenza in modalità PULL UP usando i seguenti PIN GPIO:
#27-22-23 (SX-OK-DX del Trailtech)
#24-25 (UP-DOWN del movimento note roadbook)

Bisogna quindi ripetere questi passaggi per ogni pulsante di INPUT presente 
Per quanto riguarda RTC_clock, esso va collegato alla Protobonnet, usando i pin 
1,3,5,7 e 9 (che corrispondono alle seguenti posizioni "i2c": 3,3V / SDA / SCL / Unused / GND)
Poichè la Protobonnet è posizionata sopra al Raspberry, bisogna effettuare un "riporto" delle posizioni relative.
Io la posziono capoversa facendola fuoriuscire dal Raspberry, quindi i pin a sinistra si riportano a destra e viceversa.
Bisogna posizionare il tutto per non intraclare la HDMI e la USB
Il connettore a 5 pin maschio è saldato al rovescio come si vede dalle figure
[[/images/Montage_RTC.jpg| RTC sans protobonnet]]

[[/images/03-RTC_upside-down.png|Montage RTC upside-down]]

Guarda nelle foto successive l'assemblaggio finale
Ora si deve collegare l'alimentazione principale usando il trasformatore 12V-5V DC: bisogna saldare il cavo GIALLO e NERO sul Raspberry (+5V GND)
A questo punto possiamo saldare la scheda Protobonnet al Raspberry
In questa immagine abbiamo una rappresentazione di tutti i contatti (si vede una sola linea di massa sul comando remoto cinese, oppure linee di masse separate su useremo il comando Trailtech e il comando a leva per il roadbook)
Si vedono anche le connessioni per la regolazione della luminosità schermo, che in realtà nel progetto finale non vengono usate in quanto il monitor viene usato al massimo valore di luminosità.
[[/images/Cablage_protoboard_final.png|Cablage final]]


 
## Il prodotto assemblato

Vista dal basso (porzione centrale del sandwich): si notano le resistenze (prima della connessione di RTC, luminosità e trasformatore)

[[/images/Final_dessous.jpg|Final dessous]]
 
Vista dall'alto (prima della connessione di RTC, luminosità e trasformatore)
[[/images/Final_dessus.jpg|Final dessus]]
 
Il sandwich, per valutare le dimensioni finali con RTC e l'altezza finale del progetto
[[/images/Montage_final.jpg| Sandwich]]

In questa foto si nota RTC che fuoriesce dal manufatto, i cavi rosso/blu del controllo luminosità, i cavi e il trasformatore 12V-5V, i cavi del controllo pulsantiera a destra. Ho inoltre aggiunto un interruttore generale ed un fusibile di protezione 
[[/images/Montage_integre-Zoom.jpg| Montage dans la boite]]

Il prototipo Rpiroadbook, collegato alla schermo ed inserito in un box di plastica per cibo. 
[[/images/Montage_integre.jpg|Intégration]]
[[/images/RpiRoadbook_complet_proto.jpg|Prototype complet]]
