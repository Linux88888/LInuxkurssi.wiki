**x)**

**Python Web/ Idea to Production / 2023 / Tero Karvinen**
- Palvelee asiakkaita Linuxilla, Macilla, Windowsilla, iPhonella, Androidilla - millä vain selaimella.
- Toimii käyttäjillä asentamatta mitään.
- Käyttää automaattisesti uusinta versiota ohjelmastasi.

**Django 4 Instant Customer Database Tutorial**
- Rakenna asiakastietokanta, jossa on web-käyttöliittymä.
- Useat käyttäjät voivat kirjautua sisään ja muokata asiakastietokantaa.
- Ohjeet kehitysympäristön asentamiseen ja virtuaaliympäristön luomiseen.
- Ohjeet Django-projektin aloittamiseen ja kehityspalvelimen käynnistämiseen.
- Admin-käyttöliittymän käyttöönotto ja käyttäjien lisääminen.
- Asiakastietokannan luominen ja mallien lisääminen.
- Asiakastietojen näyttäminen ja muokkaaminen admin-käyttöliittymässä.

**Deploy Django 4 - Production Install**
- Julkaise Python Django -sovelluksesi internetissä käyttämällä tuotantopalvelinta.
- Asenna Python Django 4 suositellulla Apache 2.4 ja mod_wsgi -ympäristöllä.
- Luo web-sisältöä käyttäjänä ja lisää uusi VirtualHost.
- Asenna Django VirtualEnv-ympäristöön.
- Yhdistä Python Apacheen mod_wsgi:n avulla.
- Poista DEBUG-tila käytöstä ja määritä sallitut isännät.
- Palvele staattisia tiedostoja Apache-palvelimella.
- Vianmääritys: Tarkista virhelokit ja varmista, että Django ja Apache on asennettu oikein.

**a)**

**Asennetaan paketit: **

sudo apt update

sudo apt upgrade

sudo apt install python3 python3-pip python3-venv

**Luodaan virtuaaliympäristö Pythonille**

python3 -m venv djangoenv

**Aktivoidaan viruaaliympäristö**

source djangoenv/bin/activate

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/c80c209b-b8f3-45d3-bbc8-e9f666c62e57)

Virtuaaliympäristö on aktivoituna

**Asennetaan django virtuaaliympäristöön**

pip install django

**Luodaan uusi djano projekti**

django-admin startproject myproject

**Siirrytään omaan projektiin**

cd myproject

./manage.py runserver

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/018815bb-ef01-46fb-b151-a1586ab0ef1e)

**http://127.0.0.1:8000/ kun avataan sivu nähdään, että django on asentenut oikein.**

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/bb9783db-bf4c-47c2-bb52-f4057b92d72a)


**b)**

**Luodaan uusi sovellus crm**

- ./manage.py startapp crm

Avataan nanossa tiedosto crm/models.py 

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/f8c22a50-18ef-44d1-ad46-d906e44bd5f3)

Ctrl + o tallennetaan tiedosto 

y kyllä

ctrl + x poistutaan nanosta

Avataan nanossa crm/admin.py tiedosto

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/57d6d4bf-f837-4447-8b98-f344d3687ac6)

Ctrl + o tallennetaan tiedosto 

y kyllä

ctrl + x poistutaan nanosta

**Lisätään crm asennettuihin applikaatioihin**

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/47b06d2c-9fa5-4a38-92a6-3e37be6edf5b)

Ctrl + o tallennetaan tiedosto 

y kyllä

ctrl + x poistutaan nanosta

**Luodaan tietokannat**

./manage.py makemigrations

./manage.py migrate

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/333fe3d1-14a3-489a-a9ac-52d6be4d494f)

**Luodaan admin käyttäjä**

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/697b0373-b5c5-4a76-8c70-537aedc41c1d)

**Käynnistetään kehityspalvelin**

./manage.py runserver

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/cb1e6fdf-d8d1-43ab-ba72-91ad759f5ae8)

Tämän jälkeen 127.0.0.1 tarjosi erroria. Sivu ei voi yhdistää. 

Terminaali auki ja ctrl + c (suljetaan palvelin)

Käynnistetään uudelleen kehityspalvelin

./manage.py runserver

Avataan sivu 

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/7d8cef2e-aedc-42ab-ac42-6e1337fe10f8)

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/9ab522fb-2f6e-4aaf-89ef-73d55dc398be)

Toimii siis loistavasti


**c)**


**Asennetaan päivitykset:**

 sudo apt-get update 
 sudo apt-get -y install apache2

**Luodaan uusi tiedosto**

mkdir -p publicwsgi/valtteri/static/

**Tehdään sivu**

echo "Statically see you at TeroKarvinen.com."|tee publicwsgi/valtteri/static/index.html

**Muokataan tiedostoa:**
 
sudoedit /etc/apache2/sites-available/valtteri.conf

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/64de248e-74b4-40ea-bbaa-2a01a92daa07)

Tallennus ctrl + s

poistutaan ctrl + q

**Otetaan uusi sivu käyttöön ja poistetaan vanha sivu**

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/9bcc268e-bf4f-4e82-9074-d08cb2b2779d)

**Asennetaan virtuaali django**

sudo apt-get -y install virtualenv


**Otetaan käyttöön virtuaali tila**

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/15da7736-ef27-4d71-a9ae-1c09ba5c9064)


**Asennetaan django ja luodaan uusi projekti**

![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/b6b5eee8-d016-4b60-b166-883973bb79ea)


**Yhdistetään python apacheen**

sudo apt-get -y install libapache2-mod-wsgi-py3

**Poistetaan debug**

cd publicwsgi/valtteri/

micro valtteri/settings.py

DEBUG = False

ALLOWED_HOSTS = ["localhost", "your_domain_name.com"]

**Käytetään staattisia tiedostoja**

cd publicwsgi/valtteri/

micro valtteri/settings.py

Lisätään: STATIC_ROOT = os.path.join(BASE_DIR, 'static/')

ja lopulta 

./manage.py collectstatic





