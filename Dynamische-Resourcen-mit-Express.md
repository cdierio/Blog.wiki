Hallo zurück zum nächsten Teil Nodejs, nach dem wir in meinem Vorherigen artkel einen sehr Simplen Webserivce geschrieben haben wollen wir jezt ein wenig mehr die erstellung eines Services der uns dynamisch Content Liefert. Puh klingt im ersten momnent schwierig aber mit Express auch hier leicht zu lösen. Wir nehmen unseren Service aus dem [Erster Artikel](https://github.com/cdierio/Blog/wiki/Node-JS---Getting-Start-Express-&-Node) Nun Erweitern wir unsere Methode


`                app.get("/:key", function(req, res) {`

                    `var key = req.params.key;   `

                    `if (key === "foo")`
                    `{`
                        `res.send("bar !");`
                    `}`

                    `if (key === "muh")`
                    `{`
                        `res.send("oh a cow !");`
                    `}`

                    `res.send("Hallo :)");`
                  `});`
            

und schon wird unser Service dynamsich auf dem Key reagieren. Hier ist nun einiges Möglich. Was alles zeige ich euch im nächsten Artikel.

[Tutorial-2](https://github.com/cdierio/Blog/blob/master/nodeServerStartExpressDynamischeesource.js)