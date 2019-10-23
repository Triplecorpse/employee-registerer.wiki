# HTML Page Routes
    GET /
Gives `index.html`


    GET /add
Gives `add.html`


    GET /view
Gives `view.html`


----------------
# XHR Routes
    GET /current-session
Gives an array of registeres attendees in current session


    DELETE /current-session?passid
Deletes designated `pass ID` from the current session


    GET /entry
Gives a relation table of `pass ID` and `Full Name`


    POST /entry
Creates a new entry in the table


    DELETE /entry?passid
Deletes an entry from the table


    PUT /entry
Edits an entry in the table


    GET /period?month&year
Gives a table of attendees in designated month. `pass ID`, `Full Name` and `Date and Time` should be given
------------------


# Websocket routes
    WS /connect
Creates a websocket connection for all real-time operations