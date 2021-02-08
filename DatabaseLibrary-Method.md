#  DatabaseLibrary

##  Filename includable : CONNECTSERVER.inc.php 

***

### Global Constants : 
**Variable about Default Server Information**
- $SERVER = 'localhost' <- LocalServer are use for development
- $USERNAME = 'root'
- $PASSWORD = ''

**Variable About MySQLi link connection**
- $SERVERCONNECTION = null; <- Use for connection into only one database
- $SERVERCONNECTIONS = array(); <- Use for connection into multiple database

***

### ConnectToDefaultServer($databasename,$assoc_index=null)
- $databasename - (string) the name of the database you want to connect to.
- $assoc_index - (string) the associative index for the $SERVERCONNECTIONS variable
- return true if successful connection, otherwise false

***

### ConnectToServer($databasename,$servername = null,$username = null,$password = null,$assoc_index = null)
use to connect into a server domain and database and store it in $SERVERCONNECTIONS ( if $assoc_index = null -> at $SERVERCONNECTION)
- $databasename - (string) the name of the database you want to connect to.
- $servername - (string) the name of the server domain ( if null will use -> $SERVER)
- $username = (string) the username for the access in server ( if null will use -> $USERNAME)
- $password = (string) the password for the access in server ( if null will use -> $PASSWORD)
- $assoc_index = (string) the string index where you want to store the connection in $SERVERCONNECTIONS
- return true if successful connection, otherwise false

***

### Construct_SELECTSQL($SELECT,$FROM,$WHERE,$VALUES)
- use to create the SQL string from array
- $SELECT = (array of string) put the collumn data you want to get here.
- $FROM = (string) put the table name of the data you want to get.
- $WHERE = (array of string) put the name of the variables for the conditions here ( can be null );
- $VALUES = (array of string ) put the value of the condition here respective to the $WHERE variable ( can be null );

-return string on format of SQL.

Example Output :
- SELECT `$SELECT[0]`,`$SELECT[1]`,... FROM `$FROM` WHERE `$WHERE[0]`='$VALUES[0]' AND `$WHERE[1]`='$VALUES[1]',...
- SELECT `username` FROM `users` WHERE `name` = 'Juan Dela Cruz'

### Construct_INSERTSQL($INSERT,$WHERE,$VALUES)
- use to create the SQL string from array
- $INSERT = string of the name of the table you want this data to be inserted.
- $WHERE = (array of string) put the name of the variables for the conditions here ( can be null );
- $VALUES = (array of string ) put the value of the condition here respective to the $WHERE variable ( can be null );

-return string on format of SQL.

Example Output :
- SELECT `$SELECT[0]`,`$SELECT[1]`,... FROM `$FROM` WHERE `$WHERE[0]`='$VALUES[0]' AND `$WHERE[1]`='$VALUES[1]',...
- SELECT `username` FROM `users` WHERE `name` = 'Juan Dela Cruz'
***

### QUERY_SELECTSQL($SQL,$ASSOCINDEX = null)
- use for SELECT sql queries
- $SQL - (string) the SQL string you want to query
- $ASSOCINDEX - (string) the index for the array $SERVERCONNECTIONS ( if null -> the query will use the $SERVERCONNECTION link)
- return all the associative output data from database
### Example Output:
- $data = QUERY_SQL($SQL,$ASSOCINDEX=null);
- $data[0]['username'] = user0
- $data[1]['username'] = user1

### QUERY_INSERTSQL($SQL,$ASSOCINDEX = null)
- use for INSERT sql queries
- $SQL - (string) the SQL string you want to query
- $ASSOCINDEX - (string) the index for the array $SERVERCONNECTIONS ( if null -> the query will use the $SERVERCONNECTION link)
- returns true if successful else false

***

