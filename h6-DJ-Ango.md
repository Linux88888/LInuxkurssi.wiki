x)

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

a)

**Asennetaan paketit: **
sudo apt update
sudo apt upgrade
sudo apt install python3 python3-pip python3-venv

**Luodaan virtuaaliympäristö Pythonille**
python3 -m venv djangoenv
**Aktivoidaan viruaaliympäristö**
source djangoenv/bin/activate



