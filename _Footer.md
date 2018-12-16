# **Meteorológiai állomás:**
***
## **Funkciók:**
* Hőmérséklet, légnyomás, páratartalom mérése
* adatok Sense HAT- kijelzőjén való megjelenítése
* Adatok CSV fájlba exportálása
* Adatok webes felületen, grafikonon történő megjelenítése
* Apache HTTP webszerver létrehozása, használata
* Mérési időköz testre szabhatósága
* E-mail küldése
* Időzített e-mailküldés idejének módosíthatósága


## **Kellékek:**
* Raspberry Pi számítógép ( 2, 3, Model A+,Model B+)
* RASPBERRY PI SENSE HAT
* C10-es microSD kártya (legalább 8Gb)
* 2.5A 5.1V-os univerzális tápegység
* USB Optikai egér és billentyűzet
* HDMI kábel
* HDMI kompatibilis monitor/projektor vagy átalaktó
## **Telepítés:**
* Töltse le a repositoriban (https://github.com/MEMSbeadando/MEMS_PROJEKT) fellelhető  összes fájlt zip-ben, majd csomagolja ki.
* **Sense HAT telepítése:**
Nyisson meg a terminált, majd gépelje be az alábbi parancsot:  
`wget -O - http://www.raspberrypi.org/files/astro-pi/astro-pi-install.sh --no-check-certificate | bash`
* **Apache szerver telepítése:**
Nyisson meg a terminált, majd másolja be az alábbi parancsot az apache_webszerver_for_raspberry.txt fájlból:  
`sudo apt install apache2`
`sudo chown -R pi:www-data /var/www/html/`
`sudo chmod -R 770 /var/www/html/`
`wget -O check_apache.html http://127.0.0.1`
`cat ./check_apache.html`
`sudo chown -R pi:www-data /var/www/html/Diagramm/amcharts/plugins/dataloader/examples/malna_csv.html`
`sudo chmod -R 770 /var/www/html/Diagramm/amcharts/plugins/dataloader/examples/malna_csv.html`
`sudo chown -R pi:www-data /var/www/html/Diagramm/amcharts/plugins/dataloader/dataloader.min.js`
`sudo chmod -R 770 /var/www/html/Diagramm/amcharts/plugins/dataloader/examples/dataloader.min.js`
`Futtassa a adatkeres2.py nevű fájlt.`


## **Paraméterek konfigurálása:**
Ezen művelet elvégzéséhez a parameterek.py fájl szerkesztése szükséges.  
Első lépésként meg kell adni az smtp kiszolgálót (pl.:Gmail: smtp.gmail.com:587) [server].  
Valamint az adott szerveren egy fiók e-mail címét [kuldo] és jelszavát [pw].  
Majd egy másik e-mail címet is [fogado].  
Opcionálisan beállítható még, hogy hány órakor küldjön automatikusan e-mailt a rendszer [elsoemail] és [masodikemail].  
Milyen időközönként, hány másodpercenként végezzen mérést [idokoz].  
Minden mérés után, vagy naponta kétszer küldjön tájékoztató e-mailt a felhasználónak [meresenkent].<br/><br/><br/>

_A projekthez öt fájl tartozik. A programkódokat tartalmazó: adatkeres2.py, email_kuldes.py, parameterek.py, a megjelenítésért felelős malna_csv.html és a apache_webszerver_for_raspberry.txt szövegfájl.  
Mivel a Sense Hat az épp működő Raspberry Pi felett helyezkedik el, ennek következményeként a mért hőmérséklet a valós értékekhez mérten körülbelül 10°C-kal eltér. Ez a különbség az adatkeres2.py-ban korrigálásra került.  
Az e-mail küldés funkció működéséhez elengedhetetlen az e-mal fiókban „biztonság” fül alatt a: Kevésbé biztonságos
alkalmazások engedélyezése opciónak bekapcsolása._
###