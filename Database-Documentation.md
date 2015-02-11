#Overview
Postduif runs on a sqlite database. This is an overview of the data stored in this database.
* `user`
 * `id:int`
 * `username:varchar(50)`
 * `password:varchar(250)`
 * `salt:varchar(250)`
 * `mail:varchar(50)`
 * `loc:varchar(100)` {lat,lng}
* <a name="duif"></a>`duif`
 * `id:int`
 * `name:varchar(50)` user defined
 * `speed:int` m/s, possible dependent of level
 * `level:int` optional, see training
 * [`state:enum`](#DuifState) In flight, at home, at destination
 * `user_id:int` (FK)
 * `transported:text` null if duif is at home, lat;lng if duif has been transported to other user.
* <a name="flight"></a>`flight`
 * `id:int`
 * `duif_id:int` FK
 * `start_time:int` epoch timestamp
 * `end_time:int` epoch timestamp
 * `msg_id:int` FK
* `message`
 * `id:int`
 * `msg:text`
 * `receiver_id:int` FK
 * `sender_id:int` FK
 * `sealed:boolean` maybe just int
 * `status:int` send(0), received(1) or read(2)

##<a name="DuifState"></a>Duif state
The duif's are in one of three states. These are:

_Flight_<br />
The duif is in flight. The flight is saved in the [flight table](#flight).

_At home_<br />
The duif is at the home location stored in the [duif](#duif) table.

_At destination_<br />
The duif is at the destination of its last flight. The last record in the [flight](#flight) table with a link to the corresponding duif contains the location in the end {lat,lng} field.

##{lat,lng}
{lat,lng} is a javascript object containing the latitude and longtitude. This object is stored as a string so must be parsed. This is done by using JSON.parse(str) in javascript.

##TODO
Thing to consider for the future:
* Duif transportation (carts)
* Duif housing
* Training
* Incidents (Raptors, storms, etc.)
* Send path. More receivers to get to the destination.