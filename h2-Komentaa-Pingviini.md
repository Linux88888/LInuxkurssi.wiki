x)
Järjestelmänhallinta: Käytetään 'sudo' komentoa suorittamaan tehtäviä korkeammilla oikeuksilla.
SSH-etäohjaus: ssh ja scp komentoja käytetään turvalliseen etäyhteyden muodostamiseen ja tiedostojen siirtoon.
Perusnavigointi: Käytetään komentoja kuten pwd, ls, cd, ja less liikkumiseen ja tiedostojen tarkasteluun.
Tiedostonhallinta: Komentoja kuten mkdir, mv, cp, ja rm käytetään tiedostojen ja hakemistojen luomiseen, siirtämiseen ja poistamiseen.
Paketinhallinta: apt-get ja dpkg komentoja käytetään ohjelmistopakettien hallintaan: asennukseen, päivittämiseen ja poistamiseen.

a) avasin terminaalin ja suoritin komennon sudo apt-get -y install micro
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/f9db9388-ba6a-41e9-beef-7b903cf3f340)


b) listaus toiminto ei suoraan toiminut joteh asensin lshw paketin. sudo apt-get install lshw
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/d22743c6-2a68-445c-a341-71dc3f180e34)


tämän jälkeen suoritin komennon: sudo lshw -short -sanitize
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/88811444-a8a9-4002-bf1c-ca59e55396e0)


Tietokoneen perustietoina näkyi määritetyt asetukset, jotka sitä asentaessa oli annettu. Näytönohjain on tosin pelkistetty svga II adapteri.

c)
Suoritin komennon sudo apt-get install htop tmux lynx.

Htop komento avaa näkymän:
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/8bb568a8-c66e-4342-9d66-31091104118c)

lynx komento avaa näkymän:
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/de9fdc7e-196d-4bff-b7c3-f912b9b5520c)

tmux komento avaa näkymän:
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/4a6487cc-e2e3-4781-a35f-bc9c216ad6e2)


d)

Syötin seuraavat komennot:
/ (Root Directory)
/bin/bash
ls / | head -1
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/c446a263-8910-4024-861c-ac346ebc58d8)

Syötin seuraavat komennot:
/home/valtteri/Desktop
ls /home/ | head -1
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/d9ad43b1-0852-4163-8660-24ee668ad13c)

Syötin seuraavat komennot:
/etc/passwd
ls /etc/ | grep passwd
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/ba4989f7-6f1e-4131-ae6e-4462c6c987bc)

Syötin seuraavat komennot:
/media/usbdisk
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/6aebbbbf-e13c-4997-b328-c51ca38c2312)

Syötin seuraavat komennot:
/var/log/syslog
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/fde60b05-2132-44a3-a358-c765baae26d1)

e)

Syötin seuraavat komennot:

/etc/passwd
ls /etc/ | grep passwd
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/ba4989f7-6f1e-4131-ae6e-4462c6c987bc)

Syötin seuraavat komennot:
grep -rl "valtteri"
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/2c4ef521-1c0b-47fa-a6b7-086bff1a99f0)

f) 
Aiemmin oli jo putki esimerkki: 
Syötin seuraavat komennot:
/etc/passwd
ls /etc/ | grep passwd
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/ba4989f7-6f1e-4131-ae6e-4462c6c987bc)

g) Auth.log tiedostoa ei löytynyt
![image](https://github.com/Linux88888/LInuxkurssi/assets/143414956/252e62cd-40a8-418c-b710-adf69c2a08fe)
