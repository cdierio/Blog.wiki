# Getting Start Express & Node

Mein erster Artikel zum Thema node.js express und co. Wir starten ziehmlich steil und auch zügig. In unserem ersten beispiel ist das Ziel mit Hilfe von Express einen einen Webserver zu bauen und eine Statische Html seite auszuliefern.

Vorraussetzung : 
            Installiert : nodejs
            

Als erstes brauchen wir 1 npm Package

           `npm install express`
                    
        
Nun Starten wir...

            `var express = require('express');`

            `var app = express();`
            `app.set('title', 'Node Example');`
            `app.listen(1337);`

            `console.log('system waiting at http://localhost:1337');`

            `app.get("/", function (req,res){`

                `res.send("Hallo World !"); `

            `});`
        

Schon haben wir unseren ersten Simplen Nodejs Webservice, der uns bei dem Aufruf http://localhost:1337 Hallo world Zurück liefert

[Tutorial-1-Code](https://github.com/cdierio/Blog/blob/master/nodeServerStartExpress.js)