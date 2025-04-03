
###MirApi.kt

MirApi is the object used to interface with the [[MiR Technical Description|MiR100]].
All methods throws exception if the request fails.

### Attributes

We have four attributes, two of them are constant values:
- TOKEN_TEMP, which is the authorization token that will be calculated with the method generateAuthToken()
- MIR_ROBOT_IP_TEMP, which is the constant for the MiR100 IP address
- BASE_URL, which is the url after the IP address to make calls to the API
- client, which is a multiplatform asynchronous HTTP client that allows you to make requests, handle responses and more
### Methods

#### generateAuthToken(username: String,  password: String): String 

This method generates the authentication token used to make the calls to the MiR API.

#### getMissions(): List<[[Item|Item]]>

This method fetches Missions informations and returns a list of [[Item|Item]].

#### addMissionToQueue(mission: Item): Boolean 

This method adds a selected mission to the MiR mission queue and returns a boolean indicating if the request was successful. 

#### getBotStatus(): [[BotStatus|BotStatus]]?

This method fetches the current status of the MiR returning a [[BotStatus|BotStatus object]].

#### getMaps(): List<[[Item|Item]]>

This method fetches the maps stored in the MiR100 and return a list of [[Item|Item]].

#### getMap(map: String): [[BotMap|BotMap]] 

This method fetches an individual map using the map GUID fetched from the map [[Item|Item]].
