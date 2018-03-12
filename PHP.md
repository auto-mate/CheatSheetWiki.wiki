# PHP

[Arrays](#arrays)  
[Cookies](#cookies)  
[Dates](#dates)  
[Functions and Globals](#functions-and-globals)  
[If and $_GET](#if-and-_get)  
[Include Once](#include-once)  
[Number Format](#number-format)  
[PHP Tags](#php-tags)  
[Run Function](#run-function)  
[Sessions](#sessions)  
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
e.g. Checks for "https://someaddress.php?sFilter=SomeDataPassedToThePage" OR "https://someaddress.php"  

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

    OR

    For Zero fill - just use the sprintf() function

    $pr_id = 1;
    $pr_id = sprintf("%03d", $pr_id);
    echo $pr_id;

    //outputs 001
    -----------------

    $pr_id = 10;
    $pr_id = sprintf("%03d", $pr_id);
    echo $pr_id;

    //outputs 010
    -----------------

    You can change %03d to %04d, etc. 


## Dates

example make $d as current date time take off 7 days and show as previous week number.

    $d=new  DateTime();
    date_modify($d, '-7 day');
    echo date_format($d,"W");


example format date in $row[$i] as [YYYY]-[01 to 12]-[01 to 31]   

    echo date_format($row[$i],'Y-m-d');

•d - The day of the month (from 01 to 31)  
•D - A textual representation of a day (three letters)  
•j - The day of the month without leading zeros (1 to 31)  
•l (lowercase 'L') - A full textual representation of a day  
•N - The ISO-8601 numeric representation of a day (1 for Monday, 7 for Sunday)  
•S - The English ordinal suffix for the day of the month (2 characters st, nd, rd or th. Works well with j)  
•w - A numeric representation of the day (0 for Sunday, 6 for Saturday)  
•z - The day of the year (from 0 through 365)  
•W - The ISO-8601 week number of year (weeks starting on Monday)  
•F - A full textual representation of a month (January through December)  
•m - A numeric representation of a month (from 01 to 12)  
•M - A short textual representation of a month (three letters)  
•n - A numeric representation of a month, without leading zeros (1 to 12)  
•t - The number of days in the given month  
•L - Whether it's a leap year (1 if it is a leap year, 0 otherwise)  
•o - The ISO-8601 year number  
•Y - A four digit representation of a year  
•y - A two digit representation of a year  
•a - Lowercase am or pm  
•A - Uppercase AM or PM  
•B - Swatch Internet time (000 to 999)  
•g - 12-hour format of an hour (1 to 12)  
•G - 24-hour format of an hour (0 to 23)  
•h - 12-hour format of an hour (01 to 12)  
•H - 24-hour format of an hour (00 to 23)  
•i - Minutes with leading zeros (00 to 59)  
•s - Seconds, with leading zeros (00 to 59)  
•u - Microseconds (added in PHP 5.2.2)  
•e - The timezone identifier (Examples: UTC, GMT, Atlantic/Azores)  
•I (capital i) - Whether the date is in daylights savings time (1 if Daylight Savings Time, 0 otherwise)  
•O - Difference to Greenwich time (GMT) in hours (Example: +0100)  
•P - Difference to Greenwich time (GMT) in hours:minutes (added in PHP 5.1.3)  
•T - Timezone abbreviations (Examples: EST, MDT)  
•Z - Timezone offset in seconds. The offset for timezones west of UTC is negative (-43200 to 50400)  
•c - The ISO-8601 date (e.g. 2013-05-05T16:34:42+00:00)  
•r - The RFC 2822 formatted date (e.g. Fri, 12 Apr 2013 12:01:05 +0200)  
•U - The seconds since the Unix Epoch (January 1 1970 00:00:00 GMT)  

## Sessions

start with session_start() function  
session_start() must be the absolute first thing in any document. <?php session_start();  .....  

    <?php session_start();  .....  

session_unset() Removes Vars  

     session_unset(); 

session_destroy() destroys the session  

    session_destroy(); 

session variables set with $_SESSION

    $_SESSION["VarName"]="VarValue"

## Arrays

     $ArrVar = array("A", "B", "C");  
     echo $ArrVar[0] . ", " . $ArrVar[1] . " and " . $ArrVar[2] . ".";   
     echo "<BR>";  
     echo count($ArrVar);  


## Include Once

    include_once("..\.......\FileName.php");   

## Cookies

Write  
 
    setcookie("nameOfCookie","valueToStore",<expire as int e.g. "time()+(60*60*24*365*5)" for 5 years from now>);  
 
Read  

    echo $_COOKIE["nameOfCookie"];  


##############################################################################################
if (isset($_GET['adddir']))
  {$addOK = true;} else {$addOK = false;}

$path = getcwd();

$objects = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($path), RecursiveIteratorIterator::SELF_FIRST);
foreach($objects as $name => $object){    
  if (strlen($name)>4) 
  {
    if (substr($name,strlen($name)-4,4)=='.php' ||
        substr($name,strlen($name)-3,3)=='.js'  ||
        substr($name,strlen($name)-3,3)=='.sql')
    {
      echo "<a href=\"#$name\">$name</a>"."<BR>";
      
    }
  }
}

if ($addOK == true) {

  //NB ?adddir= as C:\dir1\dir2
  $path = $_GET['adddir'];

  $objects = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($path), RecursiveIteratorIterator::SELF_FIRST);
  foreach($objects as $name => $object){    
    if (strlen($name)>4) 
    {
      if (substr($name,strlen($name)-4,4)=='.php' ||
          substr($name,strlen($name)-4,4)=='.bat' ||
          substr($name,strlen($name)-4,4)=='.vbs' ||
          substr($name,strlen($name)-3,3)=='.js'  ||
          substr($name,strlen($name)-3,3)=='.sql')
      {
        echo "<a href=\"#$name\">$name</a>"."<BR>";
        
      }
    }
  }

}


$path = getcwd();

$objects = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($path), RecursiveIteratorIterator::SELF_FIRST);
foreach($objects as $name => $object){    
  if (strlen($name)>4) 
  {
    if (substr($name,strlen($name)-4,4)=='.php' ||
        substr($name,strlen($name)-3,3)=='.js'  ||
        substr($name,strlen($name)-3,3)=='.sql')
    {
      echo "<p id=\"$name\">$name</p>"."<BR>";
      
    }
  }
}

##############################################################################################





<?php

$fileDir=getcwd();
$filelistphp=glob('*.php');
$filelistjs=glob('*.js');
$filelistsql=glob('*.sql');
$filelist=array();

array_push($filelist,$filelistphp);
array_push($filelist,$filelistsql);
array_push($filelist,$filelistsql);

foreach($filelist as $fa){
    foreach($fa as $fname){
        $fc=file_get_contents($fname);
        if ($fname != "Document.php") {
            $docout = ripComment($fc,$fname);
        }
        //echo $fname;
        //echo "<xmp>".$fc."</xmp>";
        //echo "..A<br>";
    }
}


function ripComment($fc,$fname) {
    
    $fcLine=explode(PHP_EOL,$fc);
    
    $out = template();
    
    $flinks = '';
    $multilineFlag = false;
    $replacements = array();
    $linksflag = false;
    $versionflag = false;

    foreach($fcLine as $line) {
    
        $str_start=0;
        $hiidencomment = false;    
        $printFlag = false;
        
        if (substr(trim($line),0,9) == "#@links={") 
        {
                $linksflag = true;
        }
                
        if (substr(trim($line),0,2) == "//" )
        {
            $printFlag = true;
            $str_start = 2;
        }    
        
        if (substr(trim($line),0,3) == "///")
        {$hiidencomment = true;}

        if (substr(trim($line),0,2) == "/*")
        {
            $printFlag = true;
            $multilineFlag = true;
            $str_start = 2;
        }
           
        if (substr(trim($line),0,2) == "*/")
        {
            $printFlag = false;
            $multilineFlag = false;
            $str_start = 2;
        }

        if (($multilineFlag == true || 
            $printFlag == true)     &&
            $hiidencomment == false) {
                
            if (substr(trim($line),0,1) == "@" )  {
                $atArray = explode("=",trim($line));
                array_push($replacements,$atArray); 
            }
            elseif ($linksflag == true) {
                $flinks  = $flinks . trim(substr($line,$str_start,1000));
            }
            else {
                $out = $out . trim(substr($line,$str_start,1000))."<BR>";
            }
        
        
        
        
        }

        if (substr(trim($line),0,8) == "}#@links") 
        {
            $linksflag = false;
        }

    }
    foreach($replacements as $replacement) {
        $out=str_replace($replacement[0],$replacement[1],$out);
    }
    echo "<h2><u>".$fname."</u></h2>";
    echo "";
    $flinks = tidyflinks($flinks);
    $out= str_replace('@#links',$flinks,$out);
    echo $out;
    ///print_r($replacements);

}


function template() {
    $outF =        "<table style=\"border:solid;\">
                        <tr style=\"border:solid;\"><th style=\"border:solid;\">Author</th><th style=\"border:solid;\">Date</th><th style=\"border:solid;\">Description</th></tr>
                        <tr><td>@author</td><td>@date</td><td>@procdesc</td></tr>
                    </table>
                    <br>
                    <br>
                    <h2>Links</h2>
                    <table style=\"border:solid;\">
                    <tr style=\"border:solid;\"><th style=\"border:solid;\">Source</th><th style=\"border:solid;\">From</th><th style=\"border:solid;\">To</th><th style=\"border:solid;\">Detils</th></tr></tr>
                    @#links
                    </table>
                    ";
    return $outF;
}

function tidyflinks($flinks) {
    $flinks=str_replace('#@links={','<tr><td>', $flinks);
    $flinks=str_replace(',','</td><td>', $flinks);;
    $flinks=str_replace('}#@links','</td></tr>', $flinks);
    return $flinks;    
}

///print_r($filelistphp);echo"..1<br>";
///print_r($filelistsql);echo"..2<br>";
///print_r($filelistjs);echo"..3<br>";
///print_r($filelist);echo "..4<br>";
///echo $fileDir;

?>


<?php    

/*
///Hidden Comment
@author=AM
@date=10/03/2018
@procdesc=Set Up SQL Links
/// 4 col version date author desc
#@version={
 version 1.0,
 10/03/2017,
 AM,
 Initial File Release
}#@version
#@version={
 version 1.1,
 10/03/2017,
 AM,
 Minor Change,
}#@version

/// 4 col  LinkTo(file etc)  From(y/n) To(y/n)  Desc 
#@links={
 SQL2014,
 Y,
 Y,
 Main Database Reuseable Connection
}#@links

#@links={
 Table Test,
 Y,
 Y,
 Main Database Table in SQL2014 
}#@links

*/

//Documented Comment
