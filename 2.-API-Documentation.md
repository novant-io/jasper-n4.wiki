As Jasper is a JSON-based REST API, any client may make requests to a Jasper-enabled Niagara instance.

## Authentication

Jasper uses [HTTP Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). As this passes the credentials over the wire in plain text, it's strongly recommended that you only use TLS when connecting to Niagara with Jasper.

## API Sessions

Each request that includes an HTTP `Authorization` header will create a new user session inside the Niagara web server (and associated audit log record).  To avoid this for repeated requests, you can capture the session cookie returned by the initial login, and use this instead of passing the credentials:

    // pseudocode to create session
    req := WebReq("https://192.168.1.15:443/v1/about")
    req.setBasicAuth(username, password)
    res := req1.send
    session := res.cookie.find |c| { c.name == "JSESSIONID" }

    // pseudocode to reuse session
    req = WebReq("https://192.168.1.15:443/v1/about")
    req.addCookie(session)
    res = req1.send

## Supported Endpoints

Jasper-N4 supports all standard endpoints in the [Jasper specification](https://github.com/novant-io/jasper/blob/master/jasper-spec-protocol.md):

    /jasper/v1/about   - Get information about this system
    /jasper/v1/sources - Get point sources from this system
    /jasper/v1/points  - Get point information for a source
    /jasper/v1/values  - Get current value data from points

Jasper-N4 does not currently support discovery.




