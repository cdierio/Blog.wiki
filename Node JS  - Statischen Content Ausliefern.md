Hallo bei dem 3. Teil meiner Artikel reihe Node.js heute werden wir mit Hilfe unseres "Dynamischen Werksservices" html seiten zurück liefern. Hierzu benötigen wir eine weiter Bibliothek.

            `npm install fs`
                
fs ist eine File System Api wir fügen folgenden Header hinzu

            `var fs = require('fs');`
           

nun legen wir eine HTML seite an. Gleiche Verzeichnisstiefe wie unser appServer.js 

            `index.html`

            
Wir ändern unsere dynamische Methode 

               
           ` app.get("/:key", function(req, res) {`

            `var page = req.params.key;`

            `var htmlpagefromfilesystem = fs.readFileSync(page, "utf8");`
                `res.send(htmlpagefromfilesystem);`
            `});`

            

nun unter der url http://localhost:1337/index.html wird unser html seite ausgeliefert. 

[Node-Tutorial-3](https://github.com/cdierio/Blog/blob/master/nodeServerStartExpressStaticHtmlFile.js)