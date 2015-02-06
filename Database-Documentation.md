#Overview
Postduif runs on a sqlite database. This is an overview of the data stored in this database.
* User 
 * User id
 * Usernames
 * Passwords (hashed, so also a salt)
 * E-mail addresses
 * User {lat,lng}
* <a name="duif"></a>Duif
 * Duif id
 * Name (user defined)
 * Speed (possible dependent of level)
 * Level (optional, see training)
 * [State](#DuifState) (In flight, at home, at destination)
 * Home {lat,lng}
* <a name="flight"></a>Flight
 * Flight id
 * Begin {lat,lng}
 * End {lat,lng}
 * Duif id (FK)
 * Start time

##Link tables
This is an overview of the link tables present in the database. This is not in the overview section as it does not contain any actual data.

_User > Duif_<br />
This is a table containing the links between the user and the duif's. In short, which user owns which Duif.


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