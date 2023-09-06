x) Tiivistelmä "Install Apache Web Server on Ubuntu" Tero Karvisen sivustolta:

-askel askeleelta ohjeet Apache 2 -verkkopalvelimen perusasetukselle.


Asennusohjeet:

$ sudo apt-get install apache2

Testaa paikallisesti: $ firefox "http://localhost"

Selvitä, miten palvelin löytyy verkosta: $ ip addr

Käytä omaa IP-osoitetta testaukseen: $ firefox "http://1.2.3.4"


Käyttäjien kotisivujen julkaisemiseen:

 - Ota käyttöön userdir-moduuli: $ sudo a2enmod userdir

 - Käynnistä Apache uudelleen: $ sudo systemctl restart apache2

 - Älä koskaan tee public_html hakemistoa root directoryn alle

a)

Päivitä pakettiluettelot:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/d024da0c-3266-416f-a3f4-520bdfa36666)

Asenna Apache2:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/42a087c6-90c9-45b3-9ef4-26e62363e092)

Käynnistä Apache-palvelin:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/1a5c68d3-e978-46f0-ae5f-01b36e8b78f1)

Varmista, että Apache käynnistyy automaattisesti käynnistyksen yhteydessä:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/af30a83b-891c-4869-8099-28fe4dbb95fb)

Testaa Apache-palvelimen toiminta kirjoittamalla verkkoselaimeen virtuaalikoneessa http://localhost


![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/25d626b6-0c48-4d6b-b577-e56a35483192)
