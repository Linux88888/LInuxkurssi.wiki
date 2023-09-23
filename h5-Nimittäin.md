x)

https://terokarvinen.com/2016/02/16/new-default-website-with-apache2-show-your-homepage-at-top-of-example-com-no-tilde/

- Artikkeli kertoo, kuinka määrittää Apache2-palvelin näyttämään kotisivu ilman tilde-merkkiä.

- Ohjeet sisältävät komentoja Apache2-palvelimen asentamiseksi ja määrittämiseksi.

- Artikkelissa korostetaan, että oletussivusto voidaan korvata omalla sivustolla.

https://terokarvinen.com/2018/04/10/name-based-virtual-hosts-on-apache-multiple-websites-to-single-ip-address/

- Artikkeli kertoo, kuinka isännöidä useita verkkosivustoja yhdellä IP-osoitteella Apache-palvelimella.

- Ohjeet sisältävät komentoja virtuaalisten isäntien lisäämiseksi ja määrittämiseksi.

- Artikkelissa mainitaan, että nimipohjainen virtuaalinen isännöinti on yksinkertaisempaa ja vähentää IP-osoitteiden tarvetta.

https://httpd.apache.org/docs/2.4/vhosts/name-based.html

- Dokumentti kuvaa, milloin ja miten käyttää nimipohjaisia virtuaalisia isäntiä.

- Nimipohjaiset virtuaaliset isännät mahdollistavat useiden verkkosivustojen isännöinnin yhdellä IP-osoitteella.

- Dokumentissa annetaan ohjeita virtuaalisten isäntien määrittämiseen ja selitetään, kuinka palvelin valitsee oikean virtuaalisen isännän.

a)

Vuokrataan nimi osoitteesta https:namecheap.com

Finnair.lat oli vapaana 2e vuosi. 

Syötetään tiedot ja sivu on ostettu vuodeksi.

Domain listasta pitää siirtyä advanced dns välilehdelle ja ohjata liikenne oman virtuaalipalvelun kautta.

Lisäsin uuden A rekordin sinne host @ ja value oma ip osoite ja TTL Automatic

b)

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/01fbf7df-560f-4354-884b-b739bbc4df80)

Host finnair.lat palauttaa ip osoitteen sivulle finnair.lat

Dig palauttaa dns tiedot sivustosta. Latenssi ja dns palvelimien osoitteet näkyvät ylhäällä. Noerror eli sivustolla ei ole virhettä.

c)

Kirjaudutaan omalle virtuaalipalvelimelle.

Syötetään terminaaliin seuraavat komennot:

sudo nano /etc/apache2/sites-available/finnair.lat.conf

<VirtualHost *:80> ServerAdmin webmaster@finnair.lat ServerName finnair.lat ServerAlias www.finnair.lat DocumentRoot /var/www/finnair.lat ErrorLog ${APACHE_LOG_DIR}/error.log CustomLog ${APACHE_LOG_DIR}/access.log combined </VirtualHost>

Näin on määritetty oma virtuaalihosti. Nanosta poistuttiin ctrl + x komennolla.

sudo a2ensite finnair.lat.conf

Aktivoitiin uusi sivu.

sudo a2dissite 000-default.conf

Poistettiin oletussivusto.

sudo mkdir /var/www/finnair.lat echo "Tervetuloa finnair.lat sivustolle!" | sudo tee /var/www/finnair.lat/index.html

Luotiin kansio ja sinne tiedosto html muodossa.

Käynnistetään apache uudeelleen.

sudo systemctl restart apache2

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/bb5c8026-f4a0-46ab-bc4c-7e416755c392)


Avattiin sivu finnair.lat ja se näkyy.

Sivustolle voitaisiin vielä lisätä https muoto ja ssl/TLS sertit.







Lähteet:

https://httpd.apache.org/docs/2.4/vhosts/name-based.html

https://terokarvinen.com/2018/04/10/name-based-virtual-hosts-on-apache-multiple-websites-to-single-ip-address/

https://terokarvinen.com/2016/02/16/new-default-website-with-apache2-show-your-homepage-at-top-of-example-com-no-tilde/

https://terokarvinen.com/2023/linux-palvelimet-2023-alkusyksy/#h5-nimittain
