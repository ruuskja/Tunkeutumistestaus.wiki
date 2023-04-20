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

- Cross-site scriptingillä (XSS) tarkoitetaan Web haavoittuvuutta joka mahdollistaa hyökkääjän esiintyvän uhrina. Hyökkäys tapahtuu siten että hyökkääjä muokkaa haavoittuvaa webbisivua siten että se lähettää haitallista javasscript koodia uhrin koneelle.

Minkä tyyppisiä hyökkäyksiä on?

- on pääosin kolmen tyyppisiä hyökkäyksiä
  - Reflected XSS, haitallinen koodi tulee HTTP requestissa
  - Stored XSS, haitallinen koodi tulee webbisivun tietokannasta
  - DOM-based XSS, missä haavoittuvuus sijaitsee asiakaspuolen koodissa.

Mihin sitä voi käyttää?

- Hyökkääjä voi tekeytyä uhriksi
- Voi suorittaa toimintoja joita käyttäjä voisi
- Lukea kaikkea dataa mihin käyttäjällä on oikeus
- Siepata käyttäjän crendentiaalit
- Muuttaa sivuston ulkonäköä
- upottaa troijalainen sivustolle

Miten löytää haavoittuvuudet?

- Haavoittuvuudet voi löytää helposti käyttämällä esim. Burp Suiten web haavoittuvuus skanneria tai manuaalisesti testaamalla.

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



**Liikenteen sieppaus**

Laitetaan Foxyproxysta ZAP proxy päälle ja avataan websivu. Firefox varoittaa koska emme ole vielä asentaneet sertifkaattia.

<img width="1401" alt="image" src="https://user-images.githubusercontent.com/22190595/232235488-d4522467-70ba-4e39-8144-937e209e7ddf.png">

Valitaan **Advanced** ja **Accept the Risk and Continue**

<img width="971" alt="image" src="https://user-images.githubusercontent.com/22190595/232235554-96843331-92cc-4f6a-8e2e-b644c4193948.png">

Sivusto näkyy nyt ZAPissa Sites alla:

<img width="1117" alt="image" src="https://user-images.githubusercontent.com/22190595/232235681-84d198e7-7250-42a2-8f19-218edac214e3.png">


## **b)Totally Legit Sertificate. Asenna ZAP:n generoima CA-sertifikaatti selaimeen ja osoita testillä, että pystyt sieppaamaan HTTPS-salakirjoitettua liikennettä.**

Asennetaan ZAP:n CA-sertifikaatti selaimeen seuraavasti. Avataan ZAP, valitaan **Tools** ja sieltä **Options**

<img width="930" alt="image" src="https://user-images.githubusercontent.com/22190595/232246911-6ee5c78d-3d36-4c3a-b51b-2e1c8230067d.png">

Sitten laajennetaan **Network** kohta ja valitaan **Server Certificates**

<img width="817" alt="image" src="https://user-images.githubusercontent.com/22190595/232246975-143f9eb2-c615-4760-ab98-0378190bb125.png">

Valitaan **Save** ja tallennetaan sertifikaatti esim. **Documents** kansioon.

<img width="864" alt="image" src="https://user-images.githubusercontent.com/22190595/232247068-c8143ba5-778e-4c90-9367-92f70d825cb0.png">

Sitten mennään Firefoxin Asetuksiin **Settings -> Privacy & Security -> Certificates -> View Certificates...**

<img width="1140" alt="image" src="https://user-images.githubusercontent.com/22190595/232247301-42345203-3f00-43fb-81b1-2a0118e690ec.png">

Valitaan **Import...** Valitaan äsken tallennettu sertifikaatti ja lisätään täppä kohtaan **Trust this CA to indentify websites.** ja **Ok**

<img width="814" alt="image" src="https://user-images.githubusercontent.com/22190595/232247410-2d1fb17c-0a57-42ac-b2c4-b3f0997e93a9.png">

Lisätty sertifikaatti näkyy nyt **People** välilehdellä.

<img width="812" alt="image" src="https://user-images.githubusercontent.com/22190595/232247469-a64654c5-595b-4da2-ad46-9afd0282da42.png">

Ladataan äskeinen sivu uudestaan Firefoxilla, mutta näyttää siltä että liikenne on edelleen http:tä?
KORJAUS 19.4.2023 Tuo johtui siitä että kyseyinen sivu oli httptä, kun tajusin myöhemmin kokeilla https sivua se toimi:

![image](https://user-images.githubusercontent.com/22190595/233047460-43a1ee9d-f98b-4de1-b136-45449c776a10.png)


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

<img width="562" alt="image" src="https://user-images.githubusercontent.com/22190595/232249053-8e1e020c-ddda-48d4-bb8b-06816afcb44a.png">

![image](https://user-images.githubusercontent.com/22190595/232249614-f89a0576-a301-4d15-8bda-673eae6568ab.png)

![image](https://user-images.githubusercontent.com/22190595/232249844-90938f0a-eafa-4ed0-94bc-2bfbea7b1c11.png)

![image](https://user-images.githubusercontent.com/22190595/232249945-a4651f7f-ed53-419e-87d2-684e2b38d3bf.png)

![image](https://user-images.githubusercontent.com/22190595/232250490-caf62a7f-b528-4eb6-828f-2dc8849bc9f7.png)

# Täydennys 18.4.2023:

SQL Injection (intro)

Kohta 7:

Testailin erillaisi SQL injektioita esimerkin mukaan

* Smith' OR '1' = '1
* Smith' OR 1 = 1; --
* Smith'; DROP TABLE users; TRUNCATE audit_log; -- (komentoja ketjuttamalla poistaa 'users' taulun ja tyhjentää 'audit_log' taulun

![image](https://user-images.githubusercontent.com/22190595/232775110-9959aae7-eb9a-4cb4-ac79-4ca1194b8c03.png)

# Täydennys 19.4.2023:


![image](https://user-images.githubusercontent.com/22190595/233046337-d9f73551-7c29-4a56-8685-43234142dedf.png)


SQL Injection (intro)

Kohta 11:

![image](https://user-images.githubusercontent.com/22190595/232991569-af476dec-fae6-4a3c-8baa-f64292e52b49.png)

Tehtävässä pitää hakea employees taulusta kaikki tiedot.

Yritin ratkaista tehtävän ensin seuraavalla syötteellä:

**Emplyee Name** Smith
**Authentication TAN** OR 1=1

Tuloksena virheilmoitus:

![image](https://user-images.githubusercontent.com/22190595/232999343-c7dddb6e-be7e-4edb-98d2-ec2acb63526f.png)


Seuraavaksi kokeilin muuttaa jäkimmäisen syötteen muotoon:

**Authenticatio TAN** OR '1'='1'

Se taas antoi virheilmoitukseksi:

![image](https://user-images.githubusercontent.com/22190595/232999952-24ada744-a61d-4bbf-8453-fad0bae0a0e7.png)

Sitten kokeilin vielä tätä:

![image](https://user-images.githubusercontent.com/22190595/233000740-1eb832a0-bb81-49b6-962a-8ba542740066.png)

Kun en tehtävä ei tuntunut ratkeavan katsoin ratkaisun Santun Blogista: https://santtuhurri.wordpress.com/tunkeutumistestaus-harjoitukset/

Selvisi että oikea ratkaisu oli seuraava syöte:

**Employee Name:** Smith
**Authentication TAN:** ' OR '1' = '1

![image](https://user-images.githubusercontent.com/22190595/233004393-5377d2ef-4709-4b46-8828-e984955d7ee0.png)

**Kohta 12:**

![image](https://user-images.githubusercontent.com/22190595/233004783-5e4141eb-4fc7-45c7-be84-f0e86d57b8ce.png)

Tehtävässä piti muuttaa käyttäjän John Smith SALARY taulun arvoa isommaksi kuin muilla käyttämällä hyväksi komentojen ketjutusta:

Yritin ensin seuraavaa:
Smith
3SL99A ; UPDATE employees SET salary = 85000 WHERE userid = 37648

Mutta se ei tominut. Seuraavaksi muutin syötettä siten että jätin TAN numeron pois:
Smith
; UPDATE employees SET salary = 85000 WHERE userid = 37648

Mutta kun sekään ei auttanut, katsoin vinkkiä Santulta ja sain tehtävän ratkaistua.
 
Smith
'; UPDATE employees SET salary = '85000' WHERE userid = '37648

![image](https://user-images.githubusercontent.com/22190595/233010291-5d63c59a-be67-49e6-8674-6858a55a6e90.png)

Eli olin oikeilla jäljillä, mutta minulta puutui noi heittomerkit.

**Kohta 13:**

![image](https://user-images.githubusercontent.com/22190595/233011444-ad22b188-67ec-4ca3-812b-cdb0fc06e801.png)

Tehtävässä pitää poistaa access_log taulu kokonaan. Kävin w3scoolin sivuilta (https://www.w3schools.com/sql/sql_drop_db.asp) muistelemassa SQL käskyjä, ja tuo pitäisi onnistua seuraavalla SQL lausekkeella DROP DATABASE access_log.

Syötin seuraavan lausekkeen tehtävään:

**; DROP DATABASE access_logs**
 ![image](https://user-images.githubusercontent.com/22190595/233014281-4f6bb3c1-7258-4eb1-a5e6-927c7d7600c3.png)

Se ei toiminut. Sitten muistelin että jossain olin nähnyt käytettävän DROP TABLE käskyä ja kokeilin sitä.

**; DROP TABLE access_logs**

Mutta sekään ei toiminut. Seuraavaksi katsoin vinkkiä Santulta ja huomasin että olin ollut lähellä ratkaisua, alusta puuttui ' ja lopusta -- merkit.

**'; DROP TABLE access_logs --**

![image](https://user-images.githubusercontent.com/22190595/233015648-d6a8145b-176c-47c9-9e2e-fdb6febe64ca.png)



* A2 Broken authentication:
 - Authentication bypasses: 2 2FA Password Reset

Harjoituksessa pitää pitää resetoida salasana turvakysymysten avulla, ilman että tietää kysymyksien vastauksia.

Harjoituksessa pitää käyttää proxyä, joten laitoin FoxyProxystä ZAPin päälle ja latasin sivun uudelleen. Sitten painoin ZAPn työkaluvalikosta vihreää palloa, joka pysäyttää kaiken liikenteen.

![image](https://user-images.githubusercontent.com/22190595/233035769-c4db8a24-ad22-40ca-811f-0b6c095bf8f3.png)

Tämän jälkeen menin takaisin WebGoatin puolelle ja täytin lomakkeisiin tietoa.

**Test**
**Test1**

![image](https://user-images.githubusercontent.com/22190595/233036197-553ae404-1b06-42c7-b88f-1c19ba02a594.png)
Sitten menin Zappiin ja  yritin etsiä syöttettä sieltä, tässä kuitenkaan onnistumatta. Yritin ladata WebGoatin sivun uudelleen ja vaikutti siltä että se ei enää pystynyt lataamaan sivua uudelleen.

![image](https://user-images.githubusercontent.com/22190595/233040327-6ee32ba3-c72e-419c-adf9-9c0b11437c36.png)

Tässä vaiheessa käynnistin koneen (Kali VM) uudelleen. Vaikuttaa siltä että WebGoat on mennyt rikki.

![image](https://user-images.githubusercontent.com/22190595/233048003-94d3bc7f-8b8e-4ff3-9889-1958eb4bec0a.png)

Mietin voisiko tuo johtua Virtuaalikoneen aika asetuksista, ne olivat pielessä kun asensin WebGoatin ja korjasin ne myöhemmin.

![image](https://user-images.githubusercontent.com/22190595/233059194-67c24d7d-40db-4b95-bd4b-2b53916e90b2.png)

Tässä vaiheessa ajattelin asentaa WebGoatin toiselle virtuaalikoneelle, Teron ohjeiden mukaisesti. Asensin WebGoatin Debianille, mutta jostain syystä tämä toinen virtuaalikone oli eri verkossa kuin Kali. Kun sitten myöhemmin käynnistin isäntäkoneen uudelleen, lähti Kaliin asennettu WebGoat taas toimimaan. 


* A3 Sensitive data exposure
 - Insecure Login: 2 Let's try

Harjoituksessa Webbisivu lähettää käyttäjätunnuksen ja salasanan selväkielisenä ja se pitää kaapata.

Avasin ZAPin ja varmistin että se on valittuna proxyksi Firefoxissa. Tämän jälkeen painoin tehtävän **Log in** nappia ja etsin Zapistä tunnus salasana paria ja löysinkin sen sieltä.

**Tunnus: CaptainJack**
**Salasana: BlackPearl**

![image](https://user-images.githubusercontent.com/22190595/233344933-b136c142-298d-457e-8b00-9e71d0e7babf.png)

![image](https://user-images.githubusercontent.com/22190595/233345875-8a531c9c-aa88-4862-b3ba-ea36313565b0.png)

** A7 Cross Site Scripting (XSS): Cross site scripting **
 * 2 What is XSS?

<img width="1164" alt="image" src="https://user-images.githubusercontent.com/22190595/233364219-b30f1f70-3675-400c-9a39-cadf92e7cb2e.png">


 - 7 Try It! Reflected XSS

* A8:2013 Request Forgeries
 - Cross-Site Request Forgeries
   - 3 "Basic Get CSRF Exercise"
   - 4 "Post a review on someone else's behalf"


