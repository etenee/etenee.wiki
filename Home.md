Welcome to the etenee wiki!


## Prototyyppivaiheen Backend

Tällä hetkellä Backendin uusin versio löytyy uiTest branchista.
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