# HTML Page Routes
    GET /
Gives `index.html`


    GET /add
Gives `add.html`


    GET /view
Gives `index.html`

    GET /pi
Gives `PI.html`


----------------
# XHR Routes
    GET /current-session
Gives an array of registeres students in current session. Returns `Visitor[]`.


    DELETE /current-session?passid
Deletes designated `pass ID` from the current session.


    GET /entry
Gives a relation table of `pass ID` and `Full Name`. Returns `Student[]`.


    POST /entry
Creates a new entry in the table. Accepts `body: {...Student}`.


    DELETE /entry?passid
Deletes an entry from the table.


    PUT /entry
Edits an entry in the table. Accepts `body: {...Student}`.


    GET /period?month&year
Gives a table of attendees in designated month. `pass ID`, `Full Name` and `Date and Time` should be given. Returns `Visitor[]`.

------------------


# Websocket routes
    WS /connect
Creates a websocket connection for all real-time operations. Message `type:`