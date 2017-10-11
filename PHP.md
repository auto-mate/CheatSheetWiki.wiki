# PHP

[Functions and Globals](#functions-and-globals)  
[If and $_GET](#if-and-_get)  
[Number Format](#number-format)  
[PHP Tags](#php-tags)  
[Run Function](#run-function)  
[Switch](#switch)  
[Variables](#variables)  
[Using Data From SQL Server](#using-data-from-sql-server)    

## PHP Tags
    <?php
    // LINE COMMENT
    /*
    MULITLINE COMMENT
    All php wrapped in <?php ?> Tag set
    */
    ?>

## Run Function
    loadGlobals();

## If and $_GET
e.g. Checks for "https://someaddress.php?sFilter=SomeDataPassedToThePage" OR "https://someaddress.php  

    if(ISSET($_GET["sFilter"])) {$someVar=$_GET["sFilter"];} else {$someVar="";}   
   
## Variables
All Start with \$  

## Functions and Globals

example loads Login Details to Globals..

    function loadGlobals() {  
       //This File = GLOBALS.php   
       $GLOBALS['serverName'] = 'LOCATION\SERVER';  
       $GLOBALS['UID']="uid";  
       $GLOBALS['PWD']="password";  
       $GLOBALS['Database']="dbName";  
    }

example uses Globals in function to open SQL Server Connection

    function getSQLOpen($sql) {  
 
        $GLOBALS['connection'] = array( "UID"=>$GLOBALS['UID'], "PWD"=>$GLOBALS['PWD'], "Database"=>$GLOBALS['Database']);        
        $GLOBALS['conn'] = sqlsrv_connect( $GLOBALS['serverName'] ,  $GLOBALS['connection']);

    	 //CHECK CONNECTION IS OK
        if ($GLOBALS['conn'] === false) {
            echo "error!";
            die( print_r( sqlsrv_errors(), true));
            return false;  
        }
        else
        {        
        	  $GLOBALS['stmt'] = sqlsrv_query($GLOBALS['conn'], $sql);	  		  		      
    		  $GLOBALS['fld_cnt']=sqlsrv_num_fields($GLOBALS['stmt']);
    		  $GLOBALS['fld_dta']=sqlsrv_field_metadata( $GLOBALS['stmt']);
		  return true; 
	 }
    }

example uses Globals in function to close SQL Server Connection

    function getSQLClose() {
 
        sqlsrv_free_stmt($GLOBALS['stmt']);                
        sqlsrv_close($GLOBALS['conn']);       

    }

## Switch
    switch ($Var_Name) {         			
        case 'A':
        	$SomeVar="Value1";
    		break;
        case 'B':
                $SomeVar="Value2";
                break;
        }


## Using Data From SQL Server

    $sql = "select * from table " . $sFilter . " order by Field1,Field2...";   
    
    // SEE EXAMPLE FUNCTION getSQLOpen  
    //================================  
    if (getSQLOpen($sql))  {  

         // Create Table With BOOTSTRAP classes  
         //=====================================  
         echo "<table class=\"table table-hover\">";		    

         // Write Header Row  
         //=================  
         echo "<tr>";  
         // Add Field Names To Headers	[SEE EXAMPLE FUNCTION getSQLOpen for WHERE $fld_dta is sourced from]	  
         //=================================================================================================  
        for ($i=0;$i<$fld_cnt-1;$i++) {  
          echo "<th>".$fld_dta[$i]["Name"]."</th>";   
        }  

        // End Header ROW  
        //===============  
        echo "</tr>";  

        //Write Data Rows [For $fld_cnt SEE EXAMPLE FUNCTION getSQLOpen]  
        //==============================================================  
           // * SQLSRV_FETCH_NUMERIC gets fields by Number a Named Option is Available too
           //=============================================================================
        While ($row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_NUMERIC)) {  
           // START ROW
           //==========
           echo "<tr>";  
           // FILL ROW
           //==========
           for ($i=0;$i<$fld_cnt-1;$i++) {  
             echo "<td>".$row[i]."</td>";  
           }  
           // END ROW
           //==========
           echo "</tr>";
        }  
    //END TABLE
    //==========
    echo "<table>";
    }  

## Number Format
example show var $rowTot as a decimal.   Where point is a "." thou separator is "," to 0 decimal places [prefix with \$]

    echo "\$ ".number_format($rowTot,0,'.',',');  