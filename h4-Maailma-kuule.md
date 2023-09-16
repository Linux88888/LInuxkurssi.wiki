x) 
Karvinen kertoo, miten pääset alkuun uuden virtuaalipalvelimen kanssa DigitalOceanissa ja miten saat DNS-nimen pystyyn NameCheapissa.

Muista käyttää kunnon salasanoja - aina!

Jutussa mainitaan myös muita samantyyppisiä palveluita ja vinkataan GitHub Education student packista.

Saat vinkit, miten luot uuden palvelimen DigitalOceanissa.

Lisäksi ohjeita palomuurin pystyttämiseen, miten tehdä itsellesi sudo-oikeudet ja miten pitää palvelin ajan tasalla.

Lopuksi vinkit, miten saat hienon domain-nimen NameCheapissa.

a)
Vuokrataan cloud.linode.com osoitteesta virtuaalikone:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/a39b5294-d5fa-42cc-9762-f3fd4b28816f)

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/2e1cdce5-8f96-43b6-8192-4de072f44237)

Kone on jaettu prossesorin osalta, sillä meillä ole tällä hetkellä suuremmalle kapasiteetille käyttöä.

Root salasana pitää muistaa, sillä ilman sitä ei serverin pystyttämisessä pääse eteenpäin.

Tämän salasanan pitää myös olla vahva, sillä ilman vahvaa salasanaa, joku murtautuu tälle koneelle.


b)
Otetaan ssh yhteys koneeseen ssh root@ip osoite linodesta.

syötetään salasana, joka annettiin virtuaalikonetta asentaessa.

ajetaan komennot:

 sudo apt-get update

 sudo apt-get installl ufw

 sudo ufw allow 22/tcp ja sudo efw enable ja sudo ufw allow 80/tcp

 sudo apt-get upgrade

Tehdään uusi sudo käyttäjä ja poistetaan root tunnus käytöstä.

ajetaan komennot:

sudo adduser valtteri

sudo adduser valtteri sudo

sudo adduser valtteri adm

sudo adduser valtteri admin

Avataan uusi terminaali ja yhdistetään ssh valtteri@ip osoite

Kirjaudutaan sisään ja ajetaan komennot:

sudo apt-get update

sudo apt-get upgrade

sudo käyttäjä toimii, joten voidaan sulkea root tili.

suoritetaan komennot:

sudo usermod --lock root

sudoedit /etc/ssh/sshd_config

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/0b0b285c-91b3-4c10-a77d-af005d898902)

permitrootlogin kohtaan yes tilalle kirjoitetaan no.

ctrl + o ja talletaan tiedosto

sudo service ssh restart.

Nyt root on lukittu ja ssh on käynnistetty uudelleen.

c)
Otetaan ssh valtteri@ip osoite.

Kirjoitetaan komennot:

sudo apt update

sudo apt install apache2

sudo systemctl start apache2

sudo systemctl enable apache2

echo "Tervetuloa" | sudo tee /var/www/html/index.html

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/513d09e6-3b26-4011-aa2c-665942b66ac3)

Ladattiin päivitykset ja asennettiin apache2. Käynnistettiin ja laitettiin apache2 toimivaksi.
Luotiin Apachen oletus sivun tilalle "Tervetuloa" sivu. 
Testattiin verkkoselaimella pääsyä tälle sivulle.
Sivu toimii.

d)

Ajetaan komennot:

Sudo apt-get update

Sudo apt-get dist-upgrade

Tällä päivitettiin pakettiluettelo ja poistettiin mahdolliset vanhat paketit.


Tarkistetaan logia:

Komennolla tarkastetaan verkkosivun tilastoa (tuloste on ip osoite ja selaimen malli sekä kellonaika: 

cat /var/log/apache2/access.log

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/6aadefb7-27e7-4f03-9626-158bfa8629c0)

journalctl --grep pam_ --priority err

Komennolla (Pluggable Authentication Modules) ei löytynyt vielä mitään.

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/547799ce-152e-428e-96c2-99e17b52c643)

Authentikointi näyttää vielä toistaiseksi normaalilta.

Tarkastetaan lokit vielä tältä päivältä:

journalctl --since today

Journalissa pääsee isolla G kirjaimella pohjalle, jolloin on helpompi nähdä lokin viimeisimmät vaiheet.


![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/fb088220-516a-4c41-9f33-6fd60cb350bb)

Samoista osoitteista näyttäisi tulevan yhteyksiä eli joku saattaa yrittää murtautua tai kyseessä voi olla myös bottiverkkoja, jotka skannaavat internettiä. Tämä voi olla myös vain normaalia verkkoliikennettä, josta ei tarvitse huolehtia.



Lähteet:

https://www.zdnet.com/article/botnets-have-been-silently-mass-scanning-the-internet-for-unsecured-env-files/
https://www.malwarebytes.com/blog/business/2023/04/port-scan-attacks-protecting-your-business-from-rdp-attacks-and-mirai-botnets
https://terokarvinen.com/2017/first-steps-on-a-new-virtual-private-server-an-example-on-digitalocean/
 