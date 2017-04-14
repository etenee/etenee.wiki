Welcome to the etenee wiki!


## Backend

Tällä hetkellä Backendin uusin versio löytyy testing branchista.
Backend käyttää Noden Express-kirjastoa

Backendin päätiedosto on Server.js

Tässä sisällytetään express päätiedostoon

    //import express
    var express = require('express');
    var app = express();

Tässä sisällytetään testi-valedatat data-kansiosta

    //import prototype dummy data
    var data = require ('./data/data.json');
    var fm = require ('./data/fm.json);

Tässä päätetään portti josta Serveri tarjoilee materiaalinsa

    //assign port
    var port = process.env.PORT || 3001;

Koska backend sijaitsee eri domainissa kuin front-end, on vastauksien mukana tarjoiltava
ns. CORS-header. Tässä blokissa määritetään palvelin tarjoilemaan CORS-header joka vastauksen mukana.

     //This makes the app use CORS-header with every response
     app.use(function(req, res, next) {
     res.header("Access-Control-Allow-Origin", "*");
     res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept");
     next();
    });

Tässä on määritetty testiEndpointit datan välittämistä varten.

    //default endpoint responds with var data
    app.get('/', function(req, res) {
	res.json(data);
    });

    //fm endpoint responds with var fm
    app.get('/fm/', function(req, res) {
	res.json(fm);
    });

Tässä serveri määritetään kuuntelemaan portista 3001 tulevia pyyntöjä.

    //server will listen to port 3001
    app.listen(3001);
    console.log('Listening on port ' + port);

Backend käynnistetään navigoimalla EteneeBack -kansioon, ja kirjoittamalla komentokehotteeseen

    Node Server.js

Backend tarjoilee datan selaimen osoitteessa

    localhost:3001/

sekä

    localhost:3001/fm


## JSON:it

palvelin tarjoilee dataa JSON muodossa.

students endpointin data:
> {"students": [
>   {"firstName": "RaunoXu",
>   "lastName": "Repomies",
>   "id": 17299127,
>   "totalCredits": 10,
>   "passedCourses": [
>     {"code": 12345,
>     "date": "11-06-1989",
>     "name": "Johdatusohjelmointiin",
>     "credits": 5}
>     ],
>   "courses": [{
>     "code": 123456,
>     "date": "11-06-2017",
>     "name": "Etäännytys ohjelmointiin",
>     "credits": 5
>     }],
>   "curriculum": {
>     "ops": "FM",
>     "version": "2012"
>     }
>   },

endpoint siis tarjoilee students listan joka sisältää jokaista oppilasta kohden objektin. Oppilasobjekti sisältää attribuutteina listat käytäviä kursseja, opintosuunnitelmaa ja läpäistyjä kursseja varten, sekä oppilaan tietoja kuten etu ja sukunimen sekä opintopisteiden määrän, kuten myös opiskelijanumeron.


palvelin tarjoilee myös opintosuunnitelmalistan, tällä hetkellä ainoana vaihtoehtona TOL:in opintosuunnitelman

> {"courses": [
>     {"code":"810136P","name": "Johdatus tietojenkäsittelytieteisiin", "credits": 5},
>     {"code":"811120P","name":	"Diskreetit rakenteet", "credits":	5}, 

tässä mallissa saadaan courses listan, joka sisältää yhden objektin kurssia kohden. Kurssin attribuutteina ovat kurssin koodi, nimi, sekä suorituksesta ansaittavat pistemäärät.


# Tietokannat

Palvelin käyttää Sqlite3 tietokantaa. Tämä valinta on tehty helpon jakamisen ja versionhallinnan vuoksi. Sqlite kanta sijaitsee yhdessä tiedostossa nimeltä database.db, kansiossa EteneeBack/models/
Koska tietokanta sijaitsee tiedostossa, on sen muokkaaminen ja palauttaminen vihreen tapahtuessa helppoa. Sqlite kannan voi helposti muuttaa tulevaisuudessa suoraan mySQL kannaksi.

Tiedostossa server.js

      var sqlite3 = require('sqlite3').verbose()
      var db = new sqlite3.Database('./models/database.db')

-riveillä palvelimelle tarjoillaan sqlite client sekä yhteys tietokantaan. 

SQLite kannan käyttämiseen tarvitset Sqlite clientin. Se onnistuu helposti noudattamalla esim alla mainitun linkin sisältämiä ohjeita:
https://www.tutorialspoint.com/sqlite/

Tietokannassa on tällä hetkellä users taulu käyttäjille, students taulu oppilaita varten, curriculumGroup taulu joka sisältää jokaisen curriculumin nimet, sekä taulu jokaista curriculumia kohden, joka sisältää kyseisen curriculumin kurssit. Löytyy myös passedCourses taulu, joka sisältää kaikki käydyt kurssit. Kurssit on merkattu opiskelijan numerolla ja hyväksymispäivämäärällä.

### tietokantataulujen skeemat
curriculumGroup

     CREATE TABLE curriculumGroup (curriculumName TEXT);

students

     CREATE TABLE students (studentId integer PRIMARY KEY NOT NULL, firstName varchar(30), lastName varchar(30),
     totalCredits integer, otherCredits integer, instructorId integer, curriculum varchar(30));
passedCourses

     CREATE TABLE passedCourses (courseId varchar(20), date TEXT, studentId integer);

users

     CREATE TABLE users (userId integer, firstName varchar(30), lastName varchar(30));

mikä tahansa curriculum

     CREATE TABLE curriculumLuk14(credits integer, courseId varchar(20) PRIMARY KEY NOT NULL, name varchar(30));

## scriptit

scripts kansio sisältää Javascript tiedostot joita ajamalla aiemmin käytettyjä JSON tiedostoja voi syöttää suoraan tietokantaan. Scriptit ajetaan esim näin:

    node conversion.js

# Uudet endpointit ja tietokantahaku

Kun palvelimeen ottaa yhteyden /studentsdb tai /curriculums endpointista, tarjoilee
palvelin datan tällä kertaa omasta tietokannastaan.

esim tiedostossa server.js seuraavassa blokissa suoritetaan tietokantahaku yhteyden muodostuksen jälkeen

    app.get('/studentsdb/', function(req, res) {
  	  //res.json(all);
      db.all('SELECT * FROM students', function(err, row) {
        console.log(row);
      },
      function(err, complete) {//tämä käynnistyy ensimmäisen haun jälkeen
        //console.log('complete');
        const list = { students: complete }
        passedCourses(list, function(response) {//passedCourses funktio joka ajaa valmistuttuaan funktion, 
        // joka tarjoilee vastauksen
          if (response) {
            res.json(response);
          }
        });
      });
    });

Funktio tekee useita tietokantahakuja, ja muodostaa niistä JSON tiedoston. 
PassedCourses on itse tehty moduuli, joka on sijoitettu kansioon custom_modules nimellä passedCoursesToStudents.js
Funktioiden jakaminen moduuleihin on välttämätöntä, että asynkroninen koodi pysyy luettavana.


## Clustering

Backend käyttää ns.clusterointia taakan jakamiseen usealle prosessoriytimelle.
Server.js tiedostossa

Else blokin sisälle jäävä koodi jaetaan eri workereille, joita perustetaan yksi laitteen prosessoriydintä kohden

    let cluster = require('cluster');
    //divide the app to workers (node solution for multithreading), one for each machine CPU
    //this will improve speed and recovers from errors automatically
    if (cluster.isMaster) {
      const os = require('os');
      console.log('Server type is ' + os.type());
      // Count the machine's CPUs
      var cpuCount = os.cpus().length;
      // Create a worker for each CPU
      for (var i = 0; i < cpuCount; i += 1) {
        cluster.fork();
      }
    } else {
      //this code belongs to cluster workers
      //import express
      var express = require('express');
      var app = express();


# CSV tiedostojen importtaus tietokantaan

Väestörekisteri keskusen sivuilta on ladattavissa CSV tiedostoina kaikkea mielenkiintoista suomalaisista nimistä.

https://www.avoindata.fi/data/fi/dataset/none

näitä taulukoita voidaan muuttaa sqlite3 clientillä suoraan tietokannoiksi. Alla linkki ohjeisiin

http://www.sqlite.org/cvstrac/wiki?p=ImportingFiles
