# Navigation Bar

Diese 2 Puntke müsst Ihr folgen:
*  Verlinkung CSS
* HTML

## Verlinkung CSS

Bitte den Code in euren head Tag einfügen

Bei dem navigationBar.css müsst ihr noch den richtigen Pfad angeben
* `<link rel="stylesheet" href="../css/navigationBar.css" type="text/css">`
* `<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" type="text/css">`
* `<script src="https://kit.fontawesome.com/a076d05399.js"></script>`


## HTML
Bitte den Code ganz oben bei euch auf die Seite einfügen, am besten direkt nach dem body-Tag
#### Bisschen blöd formatiert der Code aber einfach komplett kopieren, eure IDE macht das schon wieder schick  

***



`<div id="UserMenu_All_Header">`
   `<div id="All_Header_left" class="All_Header_Boxes" style="float: left; margin-right: 5px">`
        `<a href="https://osca.hs-osnabrueck.de/">`
            `<div class="outer-wrapper" style="float:left">`
                `<div class="frame" style="height: 52px">`
                    `<img id="oscaImagelogo" class="oscaLogo">`
                `</div>`
            `</div>`
        `</a>`


        <div class="dropdown" style="margin-left: 5px">
            <form action="/myGroups">
                <button class="header_button">Meine Gruppe</button>
            </form>
            <div class="dropdown-content">
                <a href="/joinGroup">Gruppe beitreten</a>
                <a href="/requirementsdefinition">Anforderungsdefinition</a>
            </div>
        </div>

        <form action="/presentation">
            <button class="header_button">Präsentation</button>
        </form>
    </div>

    <div id="All_Header_right" class="All_Header_Boxes" style="float: right">

        <div class="frame" style="float: left;">
            <a href="https://my.hs-osnabrueck.de/owa/">
                <div class="outer-wrapper" style="float:left">
                    <div class="frame" style="height: 52px">
                        <i id="mailIcon" class="far fa-envelope fa-lg" style="font-size: 25px"></i>
                    </div>
                </div>
            </a>
        </div>
        <div class="frame" style="float: left;">
            <a href="https://netcase.hs-osnabrueck.de">
                <div class="outer-wrapper" style="float:left">
                    <div class="frame" style="height: 52px">
                            <i id="netcaseIcon" class="fas fa-briefcase fa-lg" style="font-size: 25px"></i>
                        </div>
                </div>
            </a>
        </div>
        <div class="dropdown">
            <form action="/userInfo">
                <button class="header_button">Benutzer</button>
            </form>
        </div>
        <div class="dropdown">
            <form action="/logout">
                <button class="header_button">Logout</button>
            </form>
        </div>
    </div>
`</div>`
