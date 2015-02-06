#Overview
Postduif runs on a sqlite database. This is an overview of the data stored in this database.
* User data
 * User id
 * Usernames
 * Passwords (hashed, so also a salt)
 * E-mail addresses
 * User lat
 * User lng
* Duif's
 * Duif id
 * Name (user defined)
 * Speed (possible dependent of level)
 * Level (optional, see training)
 * State (In flight, at home, at other user)
* Flight
 * Flight id
 * Begin lat
 * Begin lng
 * End lat
 * End lng
 * Duif id (FK)
 * Start time