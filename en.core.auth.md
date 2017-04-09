**[>>> Contents <<<](en.index)**

## Module auth.php ##

### General description ###

Includes class ```Auth``` that is purposed to manage user authentication.


### Methods of class ```Auth``` *(class ```Auth``` extends ```LogMan```)* ###


**```__construct(mysqli $dbLink)```**

**Description**  
Sets a connection to database.

**Parameters**  
*```dbLink```* - object ```mysqli```.

** **

**```bool userLogin(string $username, string $password, bool $useCookie = TRUE, string $cookieTime = 'month', bool $log = TRUE, bool $blockBrute = FALSE)```**

**Description**  
Passes user authentication.

**Parameters**  
*```username```* - username, a string of 3-20 characters length. Allowed letters of English ABC upper and lower case, numbers and underline symbol.  
*```password```* - password, a string of 8-50 characters length. Allowed letters of English ABC upper and lower case, numbers and special characters.  
*```log```* - a flag to record event of authentication in log.  
*```useCookie```* - a flag to create cookie for the next time authentication.  
*```cookieTime```* - a parameter that sets storage time of cookie. Allowed values ```'hour'```, ```'day'```, ```'week'```, ```'two-weeks'```, ```'mounth'```, ```'half-year'``` и ```'year'```. If parameter is set incorrectly, then cookie won't be stored.  
*```blockBrute```* - a flag to temporarily block authentication of user by password after some attempts of input of incorrect passwords to prevent password brute force. ```TRUE``` - protection is used, ```FALSE``` - protection is not used.

**Return values**  
Returns ```TRUE``` in case of success. Otherwise returns ```FALSE```.

**Created session variables**  
In case of success the following session variables are created:

*```'core_auth_last_time'```* - a time of last authentication pass;  
*```'core_auth_last_ip'```* - IP of last authentication;  
*```'core_auth_uname'```* - username;  
*```'core_auth_userid'```* - user identifier in the database;  
*```'core_auth_limited'```* - a flag of the authentication's type;  
*```'core_auth_usi'```* - uniqie session identifier in the database;  
*```'core_auth_password'```* - password identifier in the database;  
*```'core_auth_ip'```* - user IP in the moment of authentication pass;  
*```'core_auth_uagent'```* - user-agent of browser in the moment of authentication pass.

** **

**```bool isSession()```**

**Description**  
Checks the state of user session.

**Return values**  
```TRUE``` if session is valid. ```FALSE``` if session is invalid, stolen, group or user are deactivated.

** **

**```bool userLogout()```**

**Description**  
Closes active user session.

**Return values**  
Returns ```TRUE``` in case of success. Otherwise returns ```FALSE```.

** **

**```bool getSession(bool $log = TRUE)```**

**Description**  
Passes user authentication using earlier saved cookie.

**Parameters**  
*```log```* - a flag to record event of authentication in log.

**Return values**  
Returns ```TRUE``` in case of success. Otherwise returns ```FALSE```.

**Created session variables**  
In case of success the following session variables are created:

*```'core_auth_last_time'```* - a time of last authentication pass  
*```'core_auth_last_ip'```* - IP of last authentication;  
*```'core_auth_uname'```* - username;  
*```'core_auth_userid'```* - user identifier in the database;  
*```'core_auth_limited'```* - a flag of the authentication's type;  
*```'core_auth_usi'```* - uniqie session identifier in the database;  
*```'core_auth_password'```* - password identifier in the database;  
*```'core_auth_ip'```* - user IP in the moment of authentication pass;  
*```'core_auth_uagent'```* - user-agent of browser in the moment of authentication pass.  

**[>>> Contents <<<](en.index)**