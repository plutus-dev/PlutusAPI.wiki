# Table of contents

### Account management
- [Register a new account](#register-a-new-account)
- [Update an existing account](#update-an-existing-account)
- [Delete an existing account](#delete-an-existing-account)
- [Log in to a registered account](#log-in-to-a-registered-account)
- [Add a user to an account](#add-a-user-to-an-account)
- [Update a user of an account](#update-a-user-of-an-account)
- [Delete a user from an account](#delete-a-user-from-an-account)

### Balance and transactions
- [Get user's credit](#get-users-credit)
- [Get user's transactions overview](#get-users-transactions-overview)
- [Get user's transaction details](#get-users-transaction-details)

### Preferences
- [Get account's preferences overview](#get-accounts-preferences-overview)
- [Get account's preference details](#get-accounts-preference-details)

---

## Register a new account
```
POST /register
```
Adds a new account to the Plutus account database. Requires e-mail address and password for the new account.

### Output
Returns a ```HTTP 201 Created``` when a new account was successfully added to the Plutus account database. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough or the account already exists.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```email``` | The account's e-mail address | Yes
```password``` | The account's password | Yes

---

## Update an existing account
```
PUT /register
```
Updates an existing account in the Plutus account database.

### Output
Returns a ```HTTP 200 OK``` when the account was successfully updated in the Plutus account database. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough. Returns a ```HTTP 401 Unauthorized``` when the client is not authenticated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The account's authentication token | Optional
```email``` | The account's e-mail address | Optional
```newpassword``` | The account's new password | Optional
```password``` | The account's current password | Yes

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---

## Delete an existing account
```
DELETE /register
```
Deletes an existing account from the Plutus account database. Requires the account's password as an extra security measure.

### Output
Returns a ```HTTP 200 OK``` when the account was successfully updated in the Plutus account database. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough. Returns a ```HTTP 401 Unauthorized``` when the client is not authenticated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The account's authentication token | Optional
```password``` | The account's password | Yes

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---

## Log in to a registered account
```
POST /login
```
Checks whether an account exists in the Plutus account database. Requires e-mail address and password *or* authentication token. 

### Output
Returns a JSON body with the account's authentication token when the request was succesful. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough or the associated account has been deactivated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The account's authentication token | Yes, unless ```email``` and ```password``` are specified.
```email``` | The account's e-mail address | Yes, unless ```token``` is specified.
```password``` | The account's password | Yes, unless ```token``` is specified.

---

## Add a user to an account
```
POST /link
```
Adds a new user to an existing account in the Plutus account database. Requires a supported institution and the username and password associated to that insitution. See [Supported institutions](https://github.com/plutus-dev/PlutusAPI/wiki/Supported-institutions) for a list of all supported institutions and their specific parameter interpretation. 

### Output
Returns a ```HTTP 200 OK``` when the account was successfully updated in the Plutus account database. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough or the associated account has been deactivated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The account's authentication token | Yes.
```institution``` | Slur of a supported institution | Yes.
```username``` | *Institution specific interpretation* | Yes.
```password``` | *Institution specific interpretation* | Yes.

---

## Update a user of an account
```
PUT /link
```
Updates a existing user of an existing account in the Plutus account database. 

### Output
Returns a ```HTTP 200 OK``` when the account was successfully updated in the Plutus account database. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough or the associated account has been deactivated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The account's authentication token | Yes.
```newpassword``` | The user's new password | Optional, *but obviously yes*.

**Note**: in order to secure user data, institution specific details cannot be edited.

---

## Delete a user from an account
```
DELETE /link
```
Deletes a existing user of an existing account in the Plutus account database. Requires the account's password as an extra security measure.

### Output
Returns a ```HTTP 200 OK``` when the account was successfully updated in the Plutus account database. Returns a ```HTTP 400 Bad Request``` and an informative JSON body when erroneous parameters were passed trough or the associated account has been deactivated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The account's authentication token | Yes.
```password``` | The account's password | Yes.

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
```token``` | The account's authentication token | Optional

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
```limit``` | amount of transactions to return | Optional (default: ```25```)
```token``` | The account's authentication token | Optional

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
```token``` | The account's authentication token | Optional

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---

## Get account's preferences overview
```
GET /preferences/
```
Gets the account's personal preferences.

### Output
Returns a JSON body of an array of preferences. Returns a ```HTTP 401 Unauthorized``` when the client is not authenticated.

### Parameters
Parameter | Description | Required?
--- | --- | ---
```token``` | The account's authentication token | Optional

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---

## Get account's preference details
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
```token``` | The account's authentication token | Optional

**Note**: the ```token``` parameter is required if the token has not yet been sent in the ```HTTP Authorization``` header.

---