## DatabaseLibrary

# Filename includable : CONNECTSERVER.inc.php 

Constants : 
$SERVER = 'localhost'; <- LocalServer are use for development
$USERNAME = 'root';
$PASSWORD = '';

ConnectToDefaultServer($databasename,$assoc_index=null)

ConnectToServer($databasename,$servername = null,$username = null,$password = null,$assoc_index = null)

Construct_SELECTSQL($SELECT,$FROM,$WHERE,$VALUES)

QUERY_SQL($SQL,$ASSOCINDEX = null)

