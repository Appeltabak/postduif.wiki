#Overview
Postduif runs on a sqlite database. This is an overview of the data stored in this database.
* user 
 * User id
 * Usernames
 * Passwords (hashed, so also a salt)
 * E-mail addresses
 * User {lat,lng}
* <a name="duif"></a>duif
 * Duif id
 * Name (user defined)
 * Speed (possible dependent of level)
 * Level (optional, see training)
 * [State](#DuifState) (In flight, at home, at destination)
 * Home {lat,lng}
* <a name="flight"></a>flight
 * Flight id
 * Begin {lat,lng}
 * End {lat,lng}
 * Duif id (FK)
 * Start time
* link_user_duif
 * id
 * user_id (FK)
 * duif_id (FK)


##<a name="DuifState"></a>Duif state
The duif's are in one of three states. These are:

_Flight_<br />
The duif is in flight. The flight is saved in the [flight table](#flight).

_At home_<br />
The duif is at the home location stored in the [duif](#duif) table.

_At destination_<br />
The duif is at the destination of its last flight. The last record in the [flight](#flight) table with a link to the corresponding duif contains the location in the end {lat,lng} field.

##{lat,lng}
{lat,lng} is a javascript object containing the latitude and longtitude.

##TODO
Thing to consider for the future:
* Duif transportation (carts)
* Duif housing
* Training
* Incidents (Raptors, storms, etc.)