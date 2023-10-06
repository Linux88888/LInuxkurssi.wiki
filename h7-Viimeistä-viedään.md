****x)** Kaikki läksyt tähän. Palauta tähän linkki kuhunkin läksyraporttisi.**


https://github.com/Linux88888/LInuxkurssi/wiki/Viikko-0-teht%C3%A4v%C3%A4

https://github.com/Linux88888/LInuxkurssi/wiki/H1-Linux-kurssi

https://github.com/Linux88888/LInuxkurssi/wiki/h2-Komentaa-Pingviini

https://github.com/Linux88888/LInuxkurssi/wiki/h3-Hello-Web-Server

https://github.com/Linux88888/LInuxkurssi/wiki/h4-Maailma-kuule

https://github.com/Linux88888/LInuxkurssi/wiki/h5-Nimitt%C3%A4in

https://github.com/Linux88888/LInuxkurssi/wiki/h6-DJ-Ango

https://github.com/Linux88888/LInuxkurssi/wiki/h7-Viimeist%C3%A4-vied%C3%A4%C3%A4n/


****y)** Lue ja tiivistä. Tiivistelmäksi riittää muutama ranskalainen viiva per artikkeli. (Tässä alakohdassa ei tarvitse tehdä testejä tietokoneella)**
**Karvinen 2018: [Hello World Python3, Bash, C, C++, Go, Lua, Ruby, Java – Programming Languages on Ubuntu 18.04](https://terokarvinen.com/2018/hello-python3-bash-c-c-go-lua-ruby-java-programming-languages-on-ubuntu-18-04/) (Voit esimerkiksi poimia tästä pari itselle relevanttia kieltä)**

- Artikkelissa esitellään, miten suoritetaan tärkeimmät ohjelmointikielet Linuxissa: Python 3, Bash, C, C++, Go, Lua, Ruby ja Java.

- Jokaiselle kielelle annetaan esimerkkikoodi ja suoritusohjeet

- Kaikki ohjelmat alkavat " Hello World" Sillä testataan että ohjelmat varmasti toimivat


**a) Käännä "Hei maailma" Pythonilla, Javalla ja C-kielellä. (Kirjoita lähdekoodi erilliseen tiedostoon, vaikka Pythonissa onkin interaktiivinen tulkki [REPL])**

Luodaan uusi tiedosto nano hei_maailma.py

Kirjoitetaan sinne koodi: print("Hei maailma!")

Tallennus ctrl + o ja exit ctrl + x

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/ad0d5704-852d-43a4-999f-57eafefe63de)

Tulostettiin luotu koodi terminaalissa.


Javalla:

nano HeiMaailma.java kirjoitettuna terminaaliin. Kirjoitetaan koodi nanoon ja tallennetaan ctrl + o ja exit ctrl + x

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/928a6e79-db90-447a-9068-31cb0a210699)

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/d97bb7bd-09af-4802-815f-76c92ed9cbcc)

Huomattavasti helpompi operaatio pythonilla. Mutta ylempänä java käännettiin ja suoritettiin javac ja java komennoilla.

C:llä)

kirjoitetaan terminaaliin nano hei_maailma.c Kirjoitetaan alla oleva koodi nanoon ja tallennus ctrl + o ja exit ctrl + x

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/14215d90-9bf5-4086-824b-ee5d30f75e45)

Käännetään koodi 
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/54703fc8-1c1f-4c37-9852-03a3ede3bfab)

Kirjoitus virhe. Kannattaisi aina kopioida koodit kirjoittamisen sijaan....

Avataan nano ja poistetaan ylimääräinen i.

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/73840040-fb10-47a4-a3ed-dc4264bbe0b8)

Käännetty koodi toimii ja tulostaa käskettäessä Hei maailma!

**b) Käännä "Hei maailma" jollain muulla kielellä (kuin Python, Java, C).**

sudo apt install ruby-full

nano hei_maailma.rb ja kirjoitetaan nanoon: puts "Hei maailma!" ctrl + o tallennus ctrl + x exit

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/8b4e86aa-baab-41b2-91dc-c4ca7b551903)

Rubyllä saadaan koodi myös suoraan näkyviin terminaalissa.

**c) Esittele Pythonin käyttöä interaktiivisena taskulaskimena. Voit käyttää myös Jupyteria, eli ipython3-liittymää.**

Python 3 avaa terminaalissa python terminaalin

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/9a77c4b6-de13-485b-9320-79c2b6046e5d)

Poistutaan exit() komennolla

**d) Tee shell script.**

Avataan  nano ja lisätään koodi:

 #!/bin/bash 

echo "Hei maailma!"


![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/487dabbf-5979-4bde-ba47-270222de9d8c)

chmod antaa oikeudet ajaa skriptin ja ./VV.sh suorittaa skriptin tämän jälkeen.

**e) Tee uusi komento Linuxiin. Osoita, että se toimii kaikilla käyttäjillä ja ilman, että tarvitsee kirjoittaa polkua tuohon komentoon. (Voit käyttää esimerkkiohjelmana äsken tekemääsi shell scriptiä)**

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/95cbe32a-c105-48ef-a5b3-28c84e16ef8f)

Käytetään järjestelmän adminia ja siirretään mv komennolla edellisessä harjoituksessa tehty harjoitus yleiseen bin kansioon, jotta myös muut käyttäjät voivat käyttää sitä. 

Käytetään chmod komentoa sen aktivoimiseksi.

Luodaan uusi käyttäjä Testi ja testataan toimivuus. Komennolla VV

Toimii

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/37fddd55-9d9c-4081-8184-bc88f06d4e57)


Käyttäjän poistaminen tosin ei onnistunut, eikä tämän kotihakemiston.

Terminaalin uudelleen käynnistämisen jälkeen:

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/b4d4d82c-e535-4823-bcbf-94a6a88d4798)


**f) Intelligent intelligence. Ratkaise vanha arvioitava laboratorioharjoitus tältä kurssilta. Saa soveltaaa. Jos harjoituksessa on kohtia, jotka ovat liian vaikeita tai kovin erilaisia kuin tällä toteutuksella opetetut, voit vaihtaa ne sopivampaan tai jopa hypätä niiden yli.**

sudo apt update 

sudo apt install apache2 php libapache2-mod-php

Asennetaan apache2 ja php kirjasto.

echo "<!DOCTYPE html><html><head><title>jorma</title></head><body><h1>Jorma Mähkylän kotisivu</h1></body></html>" | sudo tee /var/www/html/jorma.html 

Luodaan jokaiselle työntekijälle oma kotisivu. Copy paste ja vaihda nimi.

sudo adduser maija 

sudo usermod -aG sudo maija  Luodaan käyttäjä maija ja tehdään hänestä admin

echo "127.0.0.1 sleep.example.com" | sudo tee -a /etc/hosts  käytetään simuloimiseen localhost osoitetta

sudo nano /var/www/jorma/index.html  avataan jorman kotisivu

<VirtualHost *:80>
    ServerName sleep.example.com
    DocumentRoot /var/www/jorma
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

ctrl + o ja ctrl + x tallenus ja poistuminen

sudo a2ensite sleep.example.com.conf

sudo systemctl reload apache2

Luodaan ja aktivoidaan tämä sivu ja bootataan apache.

sudo apt install ufw
sudo ufw enable
sudo ufw allow 80/tcp

Asennetaan palomuuri ja otetaan se käyttöön ja mahdollistetaan liikenne portista 80


**g) Asenna arvioitavaa laboratorioharjoitusta varten itsellesi uusi tyhjä virtuaalikone. Suosittelen Debian 12-Bookworm, amd64. Koneella saa halutessasi olla paketit päivitettynä ja palomuuri asennettuna. Koneella ei saa olla näiden lisäksi muita asetuksia ja ohjelmia kuin ne, jotka tulivat tavalliesn asennuksen yhteydessä. Katso, että koneella on toimiva nettiyhteys, riittävästi kovalevytilaa ja RAM-muistia. Virtuaalikoneella ei saa olla luottamuksellisia tietoja.**

Aluksi asennetaan Virtualbox ohjelmisto osoitteesta: https://www.virtualbox.org/wiki/Downloads Tämän jälkeen valitsin: Type: Linux Version: Debian (64-bit) Hardware: base memory 8000mb ja 3 cpu Hard disk: 60gb tilaa Klikkasin finish.

Tuplaklikkasin virtuaali konetta. Kone pyysi levyn sijainti, johon valitsin image tiedoston. Seuraavaksi valitsin live version aloitus vaihtoehdoista. 

Tervetuloa valitsekieli: American english Alue: Suomi Näppäimistö: Suomi Levy: Tyhjennä kaikki ja 60gb osio Käyttäjät: Käyttäjän luonti ja salasanan ja ei valita täppää automaattinen sisäänkirjautuminen Yhteenveto: tässä kohtaa seuraava painike jäi piiloon. Tuplaklikkaamalla ruutua se tuli näkyviin. Asenna: Painoin asenna Valmis

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/635fa5eb-b036-48ec-a76e-5cebc76ae2b1)


sudo apt-get update

Sudo apt-get upgrade

sekä palomuurin porttien avaaminen ja sen päälle laittaminen.

Tämän jälkeen testasin vielä että verkkoyhteys toimii ja pääsin sivulle finnair.lat