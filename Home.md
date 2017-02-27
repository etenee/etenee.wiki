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