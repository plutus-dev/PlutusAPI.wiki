#Table of contents

### Authentication
- [Register a new user](#register-a-new-user)
- [Log in a registered user](#log-in-a-registered-user)

### Transactions
- [Get user's credit](#get-users-credit)
- [Get user's transactions overview](#get-users-transactions-overview)
- [Get user's transaction details](#get-users-transaction-details)

### Preferences
- [Get user's preferences overview](#get-users-preferences-overview)
- [Get user's preference details](#get-users-preference-details)

---

## Register a new user
```
POST /register/:institution
```
Adds a new user to the Plutus user database. Requires username and password for the new user as well as the institution the user is connected to.

**Note:** some institutions may require additional user data, eg. a student id, in order to register the new user with Plutus. See [Supported institutions](https://github.com/plutus-dev/PlutusAPI/wiki/Supported-institutions) for a list of all supported institutions.

### Output
Returns a ```HTTP 201 Created``` when a new user was successfully added to the Plutus user database. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough or additional required parameters were missing.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```:institution``` | The user's institution | Yes
```email``` | The user's e-mail address | Yes
```password``` | The user's password | Yes

---

## Log in a registered user
```
POST /login
```
Checks whether a user exists in the Plutus user database. Requires username and password *or* authentication token. 

### Output
Returns a JSON body with the user's authentication token when the request was succesful. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough or the associated user account has been deactivated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The user's authentication token | Yes, unless ```email``` and ```password``` are specified.
```email``` | The user's e-mail address | Yes, unless ```token``` is specified.
```password``` | The user's password | Yes, unless ```token``` is specified.

---

## Get user's credit
```
GET /credit
```
Gets the user's currently available credit.

### Output
Returns a JSON body with available credit and used currency. Returns a ```HTTP 401 Unauthorized``` when the client is not authenticated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The user's authentication token | Optional

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---

## Get user's transactions
```
GET /transactions
```
Gets a list of the user's 25 most recent transactions, unless an offset and/or limit are specified, from the Plutus transaction database.

### Output
Returns a JSON body of an array of transactions including general transaction information. Returns a ```HTTP 401 Unauthorized``` when the client is not authenticated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```offset``` | Zero-based offset of first transaction | Optional (default: ```0```)
```limit``` | Amount of transactions to return | Optional (default: ```25```)
```token``` | The user's authentication token | Optional

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---

## Get user's transaction details
```
GET /transactions/:id
```
Gets the details of a specified transaction.

### Output
Returns a JSON body of a specified transaction including its detailed information. Returns a ```HTTP 401 Unauthorized``` when the client is not authenticated or a ```HTTP 404 Not Found``` when the transaction's ```id``` does not exist.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```:id``` | The transaction's id | Required
```token``` | The user's authentication token | Optional

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---

## Get user's preferences overview
```
GET /preferences/
```
Gets the user's personal preferences.

### Output
Returns a JSON body of an array of preferences. Returns a ```HTTP 401 Unauthorized``` when the client is not authenticated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The user's authentication token | Optional

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---

## Get user's preference details
```
GET /preferences/:key
```
Gets the value of a specified preference.

### Output
Returns a JSON body of a specified preference. Returns a ```HTTP 401 Unauthorized``` when the client is not authenticated or a ```HTTP 404 Not Found``` when the preference's ```key``` does not exist.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```:key``` | The detail's key | Required
```token``` | The user's authentication token | Optional

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---