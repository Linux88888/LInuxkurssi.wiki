X) 

Raportin kirjoittaminen

Raportoi selkeästi, mitä teit ja mitä sen seurauksena tapahtui. Kirjoita raporttia samanaikaisesti toimien kanssa. Muistiinpanot auttavat selvittämään teknisiä ongelmia ja järjestämään ajatuksia.

Toistettava

Raportin tulisi olla toistettavissa, ja sen tulee antaa sama lopputulos toiselle opiskelijalle samassa ympäristössä. Kuvaile ympäristö tarkasti, kuten testauspaikka, päivämäärä, ja käytetty laitteisto.

Täsmällinen

Kirjaa ylös tarkasti toiminnot, kuten annetut komennot tai klikatut kohdat. Merkitse kellonajat ja kuinka kauan eri vaiheet kestivät. Raportoi, toimiko jokin asia tai ei ja miten totesit sen.

Helppolukuinen

Käytä väliotsikoita. Kirjoita selkeästi ja virheettömästi. Voi sisältää tiivistelmän raportin alussa.

Viittaa lähteisiin

Käytä viittauksia osoittaaksesi, että olet perehtynyt aiheeseen ja antaaksesi kunnian alkuperäisille lähteille.

Vakiotekstejä

Lisää tarvittaessa tekijänoikeus- ja lisenssitiedot.

Pahoja mokia

Raportoi vain se, mitä todella tapahtui. Älä plagioi. Työn tulisi olla pääosin tekijän itsensä tekemä.

X) 

Neljä Keskeistä Vapautta:

Vapaus 0: Suorita ohjelmistoa mihin tahansa tarkoitukseen. Vapaus 1: Tutki ja muokkaa ohjelmistoa (edellyttää pääsyä lähdekoodiin). Vapaus 2: Jaa kopioita avustaaksesi muita. Vapaus 3: Jaa muokattuja versioita yhteisölle (edellyttää pääsyä lähdekoodiin).



A) 

Virtuaalisen Linuxin asennus

Tein asennuksen 28.8.2023 windows kannettavalla. Aluksi asennetaan Virtualbox ohjelmisto osoitteesta: https://www.virtualbox.org/wiki/Downloads Tämän jälkeen valitsin: Type: Linux Version: Debian (64-bit) Hardware: base memory 8000mb ja 3 cpu Hard disk: 60gb tilaa Klikkasin finish.

Tuplaklikkasin virtuaali konetta. Kone pyysi levyn sijainti, johon valitsin image tiedoston. Seuraavaksi valitsin live version aloitus vaihtoehdoista. Ensimmäisellä avauskerralla kone ilmoitti:

"Not in a hypervisor partition (HVP=0) (VERR_NEM_NOT_AVAILABLE). AMD-V is disabled in the BIOS (or by the host OS) (VERR_SVM_DISABLED). Result Code: E_FAIL (0X80004005) Component: ConsoleWrap Interface: IConsole {6ac83d89-6ee7-4e33-8ae6-b257b2e81be8}" Kone piti siis käynnistää uudestaan ja biosin valikosta käydä sallimassa prosessorin hyper-v tila.

Tämän jälkeen Linux avautui hyvin ja verkkoselaimella pääsi myös tälle sivulle. Seuraavaksi aloitin Debianin asennuksen.

Tervetuloa valitsekieli: American english Alue: Suomi Näppäimistö: Suomi Levy: Tyhjennä kaikki ja 60gb osio Käyttäjät: Käyttäjän luonti ja salasanan ja ei valita täppää automaattinen sisäänkirjautuminen Yhteenveto: tässä kohtaa seuraava painike jäi piiloon. Tuplaklikkaamalla ruutua se tuli näkyviin. Asenna: Painoin asenna Valmis

Virtuaalikone käynnistyi uudelleen. Käyttäjätunnus ja salasana. Annettu salasana ei täsmää. Eli perus suomi näppäimistö, joka asetuksissa laitettiin ei todellisuudessa vastaa nykyistä näppäimistöä.Tästä seurasi lopulta koko prosessin uudelleen tekeminen. Kirjautuminen onnistui tämän jälkeen normaalisti.

[ Add a cus](https://github.com/Linux88888/LInuxkurssi/wiki/_new?wiki%5Bname%5D=_Footer)