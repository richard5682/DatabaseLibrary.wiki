`<?php
	include_once("DatabaseLibrary/CONNECTSERVER.inc.php");

        //CONSTRUCT A SQL REQUEST
	$SQL = Construct_SELECTSQL(
                                                array("username","password") // <- ARRAY OF THE SELECT COLLUMN
						,"client" // <- NAME OF THE TABLE
						,array() // <- WHERE VARIABLE NAME
						,array()); // <- WHERE VARIABLE VALUES
	if(ConnectToDefaultServer("test")){ // <- CONNECT TO DATABASE NAME: "test" at DEFAULT SERVER RETUNRS TRUE IF SUCCESSFUL
		echo("SUCCESS CONNECTION TO DATABASE!<br>");

		echo("SQL QUERY : <strong>".$SQL."</strong><br>"); 
		if ($DATA = QUERY_SQL($SQL)){ // <- QUERY THE SQL AND STORE THE FETCH DATA(ASSOCIATIVE ARRAY) IN $DATA VARIABLE
			for($i=0;$i<count($DATA);$i++){ <- LOOP TO ALL ELEMENTS OF $DATA
				echo($i." : ".$DATA[$i]['username']."<br>"); <- GET THE 'username' DATA ON $i entry
				echo($i." : ".$DATA[$i]['password']."<br>"); <- GET THE 'password' DATA ON $i entry
			}
		}else{
			echo("DATA : IM EMPTY!");
		}
	}else{

                 echo("CONNECTION FAILED!");
        }
	
?>`