### The goal

The aim of this project is to create an application that will be capable to recommend to a person the people that would suit best, according to some metrics chosen by the user and using information provided by some existing social networks.   

### Components   

* The compatibility matching algorithm that will connect people considering their common interests
* The register and login functionality
* The persistence component, that will store both the information from the user and information provided from different social networks
* The data-gatherer module, in charge with extracting the data from the social networks
* The messaging module, that will allow the users to interact each others
* The front-end, that will be the main window between the user and the application
* A set of features that will compose the user's profile

### Use-case scenarios

**Register use case**
***

* A new user wants to register on our app. 
* The user creates a new account, using his credentials.
* He can now login. 

Possible problems:
* the username already exists
* the password is not secure enough
* email is not valid

**Correct authentication**
***

* The user accesses the application
* The login page is displayed
* The user inputs correct user & password combination
* After pressing the login button, the user is redirected to the main application page

Possible problems:
* wrong password or username/email
* someone is already logged in into that account
* user is not registered

**Bad authentication**
***

* The user accesses the application
* The login page is displayed
* The user inputs invalid user & password combination
* After pressing the login button, the user is presented with an error message "Bad username or password" and asked to login again

**User allows access to social network accounts**
***

* The user logins in the application
* The user selects a social network from the list
* The user is asked to allow the application to access his social network account
* The user allows access to the application
* The application starts gathering data form the specified social network account.

**User request matching**
***

* The user defines the precision and makes request for a match 
* The matching algorithm checks for the best match, returning results best on the precision specified by the user