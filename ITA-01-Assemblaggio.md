# Come assemblare RpiRoadbook


## I componenti: per assemblare servono questi componenti



1.	Raspberry Pi Zero WH, versione wifi dotato di GPIO adapter 2x20 pins già saldato
 [[/images/raspberry-pi-zero-wh.jpg|Raspberry Pi Zero WH]]

Oppure un  raspberry PI zero W con la piedinatura GPIO adapter 2x20 pins da saldare successivamente
[[/images/raspberry-pi-zero-w.jpg|Raspberry Pi Zero W]][[/images/adaptateur-gpio-2x20-male-pour-pi-zero.jpg|connecteurs à souder]]

 
2.	Una scheda Adafruit Perma Proto Bonnet, dove saldare le resistenze ed i cavi. Il vantaggio della scheda è che permette una rapida separazione dal modulo Raspeberry senza dover dissaldare. Una piccola spesa che ne vale la pena
[[/images/Protobonnet01.jpg|protobonnet]][[/images/Protobonnet02.jpg|protobonnet]][[/images/Protobonnet03.jpg|protobonnet]]

Sulla scheda Proto Bonnet si notano tracce a doppio_lato, questo facilita l'accesso al GPIO. Osservando la prima foto dall'alto si vedono due file parallele da 20 pin cadauna, piu' sotto i pin speciali (partendo da sx verso dx abbiamo SDA, SCL, TXD, RXD, GPIO4, GPIO17, GPIO18 etc). Piu' sotto in posizione centrale ci sono 3 righe da 19 pin interconnessi dove collegare le resistenze, i pulsanti etc. SEGUE......



3.
[[/images/resistances-traversantes-025w-10k.jpg|Résistances]]

4.
[[/images/ds3231_0.jpg|Horloge DS3231]][[/images/ds3231_1.jpg|Horloge DS3231]]

5.
[[/images/adaptateur-gpio-1x20-male.jpg]]
 
6.

[[/images/DC-DC_converter.jpg|DC-DC Converter]]

7.
[[/images/fil_24awg.jpg|fil]]

8.
[[/images/JST_JWPF_2p.jpg|JSP 2 pôles]][[/images/JST_JWPF_4p.jpg|JSP 4 pôles]]


[[/images/superseal_2p.jpg| Superseal 2 pôles]][[/images/superseal_2p_M.jpg| Superseal 2 pôles]]
[[/images/superseal_3p.jpg| Superseal 3 pôles]][[/images/superseal_3p_m.jpg| Superseal 3 pôles]]


[[/images/DC_Led_5pins.jpg|DC Led 5 pins]]


9.
[[/images/APEM_637H.jpg|APEM 637H]]


[[/images/trailtech_remote.jpg|Trailtech Remote]]


[[/images/five_button_remote.jpg| Télécommande chinoise]]



10.
[[/images/capteur_trailtech.jpg| Capteur Trailtech]]
[[/images/capteur-de-vitesse-d-origine-koso.jpg|Capteur Koso]]
[[/images/compteur_decathlon.jpg|Capteur Décathlon]]
 
11.	New Haven (Réf NHD-7.0-HDMI-N-RSXN-CTU)
[[/images/nhd_7_0_hdmi_n_rsxv_ctu_SPL.jpg|New Haven]]

[[/images/adafruit_tft.jpg|Ecran Adafruit]]

12.
[[/images/Mini-HDMI.jpg|Cable HDMI]][[/images/Mini-HDMI-Micro-HDMI-4Kx2K-60Hz-C-ble-5-10-15-20-30-50-80-100 (1).jpg|Connecteurs HDMI]]

13.
[[/images/2-pi-ces-DC-pointe-prise-d-alimentation-connecteur-Jack-5-5x2-1mm-m-le-c.jpg|DC Jack 5.5x2.1]]
[[/images/micro-usb_coude.jpg|Micro usb coudé]]
[[/images/microusb-otg.jpg|Micro USB OTG]]

14.

 
##

[[/images/pullup.png|Montage pull-up]]
 

[[/images/01-Capteur_roue.png| Montage Capteur de roue]]

[[/images/02-Bouton.png| 1er bouton]]

[[/images/Montage_RTC.jpg| RTC sans protobonnet]]

[[/images/03-RTC_upside-down.png|Montage RTC upside-down]]

[[/images/Cablage_protoboard_final.png|Cablage final]]
 
## Le résultat


[[/images/Final_dessous.jpg|Final dessous]]
 

[[/images/Final_dessus.jpg|Final dessus]]
 

[[/images/Montage_final.jpg| Sandwich]]
 
[[/images/Montage_integre-Zoom.jpg| Montage dans la boite]]

 
[[/images/Montage_integre.jpg|Intégration]]
[[/images/RpiRoadbook_complet_proto.jpg|Prototype complet]]
