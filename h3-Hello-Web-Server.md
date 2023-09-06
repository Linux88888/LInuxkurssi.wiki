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


b)

Avataan Apache access.log:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/c5f69b08-c968-4087-92b0-f090c24d292d)

127.0.0.1 on IP-osoite, josta pyyntö on tehty ja se on local hostin osoite, koska komento suoritetaan omalta virtuaali koneelta.

Get on tyyppi ja tässä tapauksessa HTTP.

200 tarkoittaa että pyyntö onnistui

3380 on vastauksen koko tavuina

User-agent kertoo selaimen ja käyttöjärjestelmän tiedot

c)

Uuden public html sivun luonti ei aluksi onnistunut, koska käyttäjillä ei ollut oikeuksia luoda public_html tiedostoa, koska kaikki kansiossa sisällä oleva on julkaistavissa internettiin. Alla olevassa kuvakaappauksessa mkdir tiedosto public_html on jo luotu ja sen takia sitä ei voi luoda uudelleen.

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/d288bab1-7a5b-4946-b918-db98c9aecb49)

On erittäin tärkeä avata oikea kansio cd public_html komennolla, jotta nano osaa tallentaa tiedoston oikeaan paikkaan.

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/4f9aaf17-4db1-4e7b-96ec-4d7d4e61c0f8)


![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/1d4fe71a-e25b-4c2f-995d-41e9232f28a1)

Avataan nano index.html ja kirjoitetaan yksinkertainen html koodi, jolla testataan sivuston toimintaa. Nano tiedosto tallennetaan ctrl + 0 ja ohjelmasta poistutaan komennolla ctrl + X.

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/c0be6fca-5025-4033-9ab8-403b50c17ba4)


Testataan sivua ja avataan selain. Avataan sivu localhost/~valtteri/ ja sivu näkyy osoitteessa localhost/~valtterti/

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/89f8b0dc-1329-4666-8bf8-de691cce6d9c)


e)

Avataan jälleen nano index.html public_html kansiossa ja muokataan koodi seuraavanlaiseksi:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/d63343f6-30e1-4ede-aea8-fd525fcf0df5)

Testataan koodi osoitteessa: https://validator.w3.org/nu/#textarea

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/fcf308ee-6ac2-4a9c-ae75-f76a4c0b5d86)

Koodi on validi html5.

f)

Otetaan komento curl -I teron sivulle.

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/362058d7-44cf-4f8e-888e-cebdddb8cd52)

 - 404 virhe on tyypillinen sivua ei löydy
 - cache-control kertoo välimuistin  keston sekuntteina
 - content type on html ja merkistö UTF-8
 - date kertoo koska vastaus lähetettiin palvelimelta
 - expires kertoo milloin välimuistin vastaus vanhenee
 - server palvelinohjelmiston nimen
 - vary tarkoittaa että pyynnöstä riippuen voi tulla erilainen vastaus
 - content length kertoo sisällön pituuden tavuina


Curl teron sivut taas palauttaa:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/d055715d-132f-4fc9-8b8b-4f4cba2ce7d3)


Get pyyntö on lähetetty ja vastauksena saadaan html koodin teron sivuilta. Tämä on Teron verkkosivun näkymä, tosin verkkosivula se näkyy vain tekstitiedostona, jollei käytä näytä sivunlähdekoodi ominaisuutta.



Lähteet: 

https://validator.w3.org/nu/#textarea

https://terokarvinen.com/2012/short-html5-page/

https://terokarvinen.com/2008/05/02/install-apache-web-server-on-ubuntu-4/

http://example.com/~tero

https://terokarvinen.com/2023/linux-palvelimet-2023-alkusyksy/#h3-hello-web-server

Tunti materiaali, eli omat muistiinpanot.

