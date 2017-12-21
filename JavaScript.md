# JavaScript

[ADO in JS](#ado-in-js)  
[ADO - USE MSAccess in IE Javascript](#ado-use-msaccess-in-ie-javascript)  
[Concatanate](#Concatanate)  
[Common Commands](#common-commands)  
* [Alert](#alert)  
* [getElementById](#getelementbyid)
* [getElementsByTagName](#getelementsbytagname)


[onclick](#onclick)  
[operators](#operators)  
[Run Script That Belongs to a Frame](#run-existing-script)  
[Scroll and Set Interval](#scroll-and-set-interval)  

### Run Existing Script
### Run Javascript that exists in a named frame  

    document.iframeResult.window.myFunction() 

[runs myFunction from browser console when its in an iframe called "iframeResult"]

### ADO in JS
### ADO WildCard
    Not Just JavaScript but [  U S E  %    N O T  *   ] when using LIKE in Access even if query saved in Access!

### ADO USE MSAccess in IE Javascript 
 ****   Get Recordset from MSAccess as Javascript Array For File "C:\\FolderA\\FolderB\\..\\...DatabaseName.accdb" And PASSWORD='password' [IE Only]
  
    function ReadAccess(sql) {var adoConn = new ActiveXObject("ADODB.Connection");

      var adoRS = new ActiveXObject("ADODB.Recordset");

      try {adoConn.Open("Provider=Microsoft.ACE.OLEDB.12.0;Data Source='C:\\FolderA\\FolderB..\\..\\DatabaseName.accdb';Jet OLEDB:Database Password='password'");}  

      catch(err) {alert(err + "Login Error");} 

      adoRS.Open(sql, adoConn, 1, 3); 
      var fc = adoRS.Fields.Count; 
      ds=[]; 

      while (adoRS.EOF==false)    
        {rs=[]; 

         for (i=0;i<fc;i++) 
           {rc=adoRS.Fields(i).value.toString();
            rs.push(rc);
           } 

        ds.push(rs); 
        adoRS.moveNext();
        } 

      adoRS.Close(); 
      adoConn.Close(); 

      return ds;
      }  

## Concatanate

Use +

## Common Commands

## alert  

    alert('SomeText');

## getElementById  

    document.getElementById("idName").innerHTML="New Value";
    var SomeVar1=document.getElementById("idName").innerHTML;
    var SomeVar2=document.getElementById("idName");

## getElementsByTagName  

  Below returns and object of the styles in the first DIV

    document.getElementsByTagName("DIV")[0].style  

  Below returns how many DIV's

    document.getElementsByTagName("DIV").length  

  Below writes DIV's contents to console via debug  

    for (i=0;i<document.getElementsByTagName("DIV").length;i++) {console.debug(document.getElementsByTagName("DIV")  [i].innerHTML);}


## operators  

    && And
    || Or
    !  Not
    == Equals
    
##  onclick

e.g. in <button 

    onclick="function('Value For function')" 
    onclick="Alert('Hello World')" 

### Scroll And Set Interval

     function StartScroll() {
           scrollTimer=setInterval(function() {
           var n=window.pageYOffset;
           window.scrollBy(0, 1);
           if (n==window.pageYOffset)
	     {window.scrollTo(0, 0);}},100);
        }

        function ClearScroll() {
           clearInterval(scrollTimer);
        }