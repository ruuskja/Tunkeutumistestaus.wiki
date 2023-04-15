## x) **Lue ja tiivistä. (Tässä x-alakohdassa ei tarvitse tehdä testejä tietokoneella, vain lukeminen tai kuunteleminen ja tiivistelmä riittää. Tiivistämiseen riittää muutama ranskalainen viiva.)
* PortSwigger: [SQL injection](https://portswigger.net/web-security/sql-injection)
* PortSwigger: [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)

###  PortSwigger: SQL injection:

Mitä on SQL injektio?

- SQL injektio on web haavoittuvuus, joka sallii hyökkääjän muuttavan SQL kyselyjä joita sovellus tekee tietokantaansa.
- Se sallii hyökkääjän nähdä tietoa jota sovelluksen käyttäjä ei normaalisti näe ja joskus jopa muuttaa tai poistaa sitä.
- Joskun hyökkääjä voi jopa päästä tunkeutumaan palvelimelle missä sovellus pyörii.

Mikä vaikutus on onnistuneella SQL injektio hyökkäyksellä?

- Onnistuessaan hyökkääjä voi päästä käsiksi esim. salasanoihin ja muihin sensitiivisiin tietoihin.
- Monet viime vuosina julkisuudessa olleista hyökkäyksistä ovat olleet SQL injektioita. 

Esimerkkejä SQL injektiosta

- Voidaan muutella hakua ja saada haettua ???

Miten havaita SQL injektio haavoittuvuudet

- Suuren osan SQL haavoittuvuuksista löytää käyttämällä esim. Burbn Web haavoittuvuus skanneria
- Haavoittuvuuksia voi myös etsiä manuaalisesti testaamalla systemaattisesti sovellusta.

Miten estää SQL injektio

- SQL injektioita voidaa estää tehokkaasit parametrisoimalla kyselyjä.
- Sovelluksen ei pidä koskaa luottaa käyttäjän syötteisiin.

###  PoertSwigger: Cross-site scripting:

Mitä on Cross-site scripting?

Cross-site scriptingillä (XSS) tarkoitetaan Web haavoittuvuutta joka mahdollistaa hyökkääjän

Minkä tyyppisiä hyökkäyksiä on?

Mihin sitä voi käyttää?

Haavoittuvuuden vaikutukset?

Miten löytää haavoittuvuudet?

Miten estää höykkäykset?

## **a) ZAP! Asenna ZAP välimiesproxy ja näytä, että pystyt sieppaamaan liikennettä selaimesta.**

**ZAP asennus**

Asensin ZAPin Kaliin näillä ohjeilla (https://www.kali.org/tools/zaproxy/)

$ sudo apt install zaproxy

<img width="762" alt="image" src="https://user-images.githubusercontent.com/22190595/232232545-1980fb8e-dcc9-486a-82d1-cbece50f6bb3.png">

**ZAPin käyttäminen**

Zapin käyttäminen on helpointa kun ensin asennetaan Firefoxiin FoxyProxy lisäosa jonka avulla proxyn vaihtaminen käy helposti.

<img width="944" alt="image" src="https://user-images.githubusercontent.com/22190595/232234057-7d1f82e9-f035-4cc3-a0c7-4cb50ccbce88.png">

Asennuksen jälkeen lisätää ZAP proxyksi.

<img width="917" alt="image" src="https://user-images.githubusercontent.com/22190595/232232736-094e7a53-ffd8-4525-880d-db420cd645dd.png">



**Liikenteen sieppaus

## **b)Totally Legit Sertificate. Asenna ZAP:n generoima CA-sertifikaatti selaimeen ja osoita testillä, että pystyt sieppaamaan HTTPS-salakirjoitettua liikennettä.**

## **c) Intercept. Pysäytä hakupyyntö, muokkaa sitä ja päästä se palvelimelle.**

## **d) Vuohi. Asenna WebGoat ja kokeile että pääset kirjautumaan sisään.**

Asensin WebGoatin Kaliin näillä Teron ohjeilla: https://terokarvinen.com/2020/install-webgoat-web-pentest-practice-target/

Kirjauduin sisään ja varmistin että koneessa on yhteys internettiin pingaamalla Googlen DNS palvelimen IP-osoitetta 8.8.8.8.

![image](https://user-images.githubusercontent.com/22190595/230763449-9b6a627e-1f0d-4e8a-8d18-b36bb6cd3f1a.png)

Seuraavaksi asensin Javan sekä muita hyödyllisiä ohjelmia.

$ sudo apt-get update
$ sudo apt-get -y install openjdk-11-jre ufw wget bash-completion

Sitten laitoin palomuurin päälle:

$ sudo ufw enable

![image](https://user-images.githubusercontent.com/22190595/230764577-2215d782-ae68-4df6-8aa2-8252f9f385e9.png)

Tämän jälkeen latasin Webgoat 8 osoitteesta: https://terokarvinen.com/2020/install-webgoat-web-pentest-practice-target/webgoat-server-8.0.0.M26.jar

$ wget https://terokarvinen.com/2020/install-webgoat-web-pentest-practice-target/webgoat-server-8.0.0.M26.jar

![image](https://user-images.githubusercontent.com/22190595/230764845-e50d90a3-8fc1-48aa-b3eb-d4ad227526f2.png)

$ java -jar webgoat-server-8.0.0.M26.jar

Seuraavaksi avataan Firefox ja avataan osoite: http://localhost:8080/WebGoat/

![image](https://user-images.githubusercontent.com/22190595/230765392-b85ec4d2-fd24-418f-a6bd-10aca86c6f78.png)

Sitten vielä rekisteröinti ja asennus on valmis.

![image](https://user-images.githubusercontent.com/22190595/230782458-6bd85383-542b-4e43-aa63-6875409b5a2e.png)

Kun rekisteröinti on tehty, ollaan sisällä WebGoatissa.

![image](https://user-images.githubusercontent.com/22190595/230782581-a79f92bc-8aed-4333-9da3-e63678a6fb18.png)

## **e) Vauvavuohi. Ratkaise WebGoatista tehtävät "HTTP Basics" ja "Developer tools". Katso vinkit alta.**

**HTTP Basics:**

-WebGoat käytti HTTP komentoa POST
-"What is the magic number:" tätä kysymystä en ymmärtänyt
![image](https://user-images.githubusercontent.com/22190595/232088610-3d50e8ec-a2bb-4e2a-8f7e-4345af78aad7.png)

**Developer Tools:**

Using the console

![image](https://user-images.githubusercontent.com/22190595/232200936-d0ee0396-b9bd-41d6-b2d7-9cebffebdb60.png)

Working with the Network tab
-WebGoatin harjoitukset on tehty chromelle, mutta käytän Kaliin asennettua Firefoxia jonka Developer toolsit ovat erillaiset ainakin näkymältään. Löysin oikean vastauksen käyttäen hakutoimintoa ja hakusanana "networkNum"

![image](https://user-images.githubusercontent.com/22190595/232201647-3a52d41a-8c76-4a34-8a6e-192e78523502.png)




## **f) SELECT * FROM student. Ratkaise [SQLZoo:sta](https://sqlzoo.net/wiki/SQL_Tutorial): 0 SELECT basics, 2 SELECT from World kohdat 1-5.**

**0 SELECT basics**

1. 
<img width="803" alt="image" src="https://user-images.githubusercontent.com/22190595/232202349-2ec6239f-5ac8-4a7e-9287-294a3521acab.png">

2.
<img width="810" alt="image" src="https://user-images.githubusercontent.com/22190595/232202447-2b3c2622-fef3-4e20-9e7d-ad646679ad68.png">

3.
<img width="807" alt="image" src="https://user-images.githubusercontent.com/22190595/232202479-4f1130ac-2654-4a72-b112-99ff2721c49b.png">


**2 SELECT from World**

**1.**
<img width="1084" alt="image" src="https://user-images.githubusercontent.com/22190595/232202620-f381624e-6a6d-4555-8830-47fdccf0b84c.png">

**2.**
Muokattiin hakua niin että "=" korvattiin ">=" merkillä ja numeroarvo muutettiin luvuksi 200000000, jolloin saatiin haettua maat joiden asukasluku on yli 200 miljoonaa.

<img width="859" alt="image" src="https://user-images.githubusercontent.com/22190595/232202699-b3579d68-e7be-44a1-a30c-cadd5c90090f.png">

**3.**

<img width="903" alt="image" src="https://user-images.githubusercontent.com/22190595/232203034-5ade6993-eb14-4a31-a6f5-276c397525e8.png">

**4.**

![image](https://user-images.githubusercontent.com/22190595/232203219-082e8773-57fa-42b9-82a4-3c296e48d0d1.png)


**5.**

![image](https://user-images.githubusercontent.com/22190595/232203450-328c643f-3525-43a8-8e2f-60220387cf3c.png)



## **g) Ratkaise WebGoatista*:**
* A1 Injection (intro)
* A2 Broken authentication:
 - Authentication bypasses: 2 2FA Password Reset


