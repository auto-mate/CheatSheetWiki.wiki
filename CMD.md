# CMD

## [Home](home.md)  

* [Clip](#clip)
* [Change Directory](#change-directory)
* [Copy](#copy)
* [Dir of Sub Dirs](#dir-of-sub-dirs)
* [Escape Charachters](#escape-charachters)
* [FOR items In a List](#for-items-in-a-list)
* [FINDSTR](#findstr)
* [Groups](#groups)
* [HEAD](#head)  
* [HELP](#help)  
* [IF](#if)
* [Joining Commands](#multipart-commands)
* [Keyboard Shortcuts](#keyboard-shortcuts)
* [Path](#path)
* [Pipes](#pipes)
* [Prompt - Changing](#prompt)
* [Redirect Output](#redirect)
* [Set](#set)
* [Substring](#substring)
* [Sleep](#sleep)
* [Taskkill](#taskkill)
* [WMIC](#wmic)
* [Useful Commands](#useful-commands)
* [User ACL Functions](#user-acl-functions)  
* [Variables Set](#variables-set)

## FOR items in a List
NB Use a single % at the command prompt but two e.g. %% in a bat file  


**A list which results from a command (use /F and the command in single quotes '')**

    FOR /F %a IN ('dir /b /a:d') DO dir %a
    :: %a can be named as a,b,c etc and is the value of the itteration in the 'quoted command'
    :: This runs dir /b /a:d (bare directory listing with attribute of directory as a command 
    :: because it's in single quotes ‘’ unquoted and quoted in backticks have other meanings)
    :: for each dir found it then runs dir on that item (%a).
    

NB use for /F "tokens=1*" %a in ('dir') do echo %a%b to show whole row as %a will just show first item delimited by space
 
**Using a list which is a string**

    FOR %a  IN ("A Broken Clamp" is no good) do @echo %a
    :: results in
    :: "A Broken Clamp"
    :: is
    :: no
    :: good

    **OR**

    FOR %%t IN (a bee cee dee) DO (Echo %%t & Echo OK)  
    :: Note double %% indicates use in a bat file

    NB use %~a to remove surrounding quotes "" see FOR /? for more expansions

**Use Steps**

    ::Enter as (From,Step Size,Maximum)

    FOR /L  %a IN (1,3,12) do @echo %a
    1
    4
    7
    10

**Additional Examples**

:: Create an SQL string to make a 56 field table each field named as its number

    :: Counts FROM 2 to 56 in intervals of 1 & Calls :SubroutineOne with variable %%x OR %1 
    :: Returns a (SET type) var SQL as ,[2] varchar(max),[3] varchar(max)....,[56] varchar(max)
    
    FOR /L %%x IN (2,1,56) DO CALL :SubroutineOne %%x
    
    :: Set SQL var to be a new value plus the old SQL var by writing it as %SQL% in some new text
    SET SQL=USE Database; CREATE TABLE Database.dbo.%TEMPTABLE% ([1] Varchar(MAX) %SQL% )

    :: For only items in the list it calls :SubroutineTwo with variable %%i OR %1 to remove spaces
    FOR %%i in (6,7,8,35,36,39,40,48,49,50,51,52,53,54,55) DO CALL :SubroutineTwo %%i

    goto:eof

    :SubroutineOne
       SET SQL=%SQL% ,[%1] varchar(max)
       ::  goto:eof is like end of file or end of subroutine!
       goto:eof

       
    :SubroutineTwo
       :: for supplied value remove any spaces
       sqlcmd -S SERVER\SQLEXPRESS -E -Q "update Database.dbo.TABLEname	SET [%1]= replace([%1],' ','')"
       goto:eof




## IF

Used to test errorlevels, file exists and comparisons 

    IF [NOT] string1==string2 (  
      CMD1....   
    ) ELSE (  
      CMD2....  
    )  

    :: Test SET variable
    IF DEFINED variable cmd  
    :: Test string comparison
    IF string1 comp string2 cmd
    :: comparison values EQU NEQ LSS LEQ GTR GEQ

    :: use flag /I for case insensitive
    :: NB it is sensitive to line endings etc
       
    
### Multipart Commands  

    & (Runs multiple commands e.g. "DIR & PAUSE")  
    ^ (Allows multiple lines  e.g. "DIR & ^"   )
      (2nd line..................  "more? DIR" )  [Runs 2 Dir Listings]

Use to break line

    Dir^
     Dir

NB no space after ^ and space on new line!   

### Prompt  

    :: creates std prompt _"drive:\path...>"_  **WHERE** $P=Path $G =>
    Prompt $P$G 

### Redirect

    ::STDOUT to newfile.txt  
    _COMMAND_ 1> newfile.txt 
    
    ::STDERR to errfile.txt     
    _COMMAND_ 2> errfile.txt

### VARIABLES SET

    SET X=SOMETHING
    USE X as follows
    ECHO %X%

### Substring

    :: To get THING FROM SOMETHING
    SET X=SOMETHING
    ECHO %X:~4,5%

## Pipes  

Pipes redirect the output of one command into anther.  
The below will return all lines in directory listing containing "txt"  

    DIR | FINDSTR /C:"txt"  

Below will return all lines of tasks containing "iexplore"  

    TASKLIST | find "iexplore"  

View a list of exe file(s) in the notepad app

    dir /b | find ".exe" > findlist.txt | notepad findlist.txt

##  Taskkill

Kill a PID  with /T terminate child processes and /F Force

    taskkill /PID 1234 /T /F

Kill all where FI (filter) equals 'iexplore.exe*'  

    taskkill /F /FI "Imagename eq iexplore.exe*"  

Kill every instance of notepad NB backquotes allow command to be looped, "delims == " i.e. space chops on whitespace.

    FOR /F "usebackq delims== " %i IN (`tasklist`) DO IF %i == notepad.exe (taskkill /F /IM notepad.exe)

## WMIC  

Additional Info Data Source and Actions  

## Sleep  

Sleep for 15 Seconds  [NB May need to use START For Prior Command to get command to run as Sync]

    C:\Windows\...\sleep.exe 15  

## Clip

Copies to clipboard  

    clip < file.txt  

Or say

    dir | clip    

## Useful Commands

    @echo off runs command without showing it.
    charmap (window of fonts showing each letter)
    start . (opens file explorer in the current directory)
    timeout.exe /T Secs (Waits Seconds)  

## Keyboard Shortcuts    

    F7 Select a previous command
    ctrl+end clear from cursor to end of line
    ctrl+home clear from cursor to start of line    
    ctrl+a select whole command
    shft+end select to end of line
    shft+home select to start of line    
    shft+up/down select up and down
    ctrl+shft+end select to end of console
    ctrl+shft+home select to start of console
    ctrl+right skip to next word in command
    ctrl+left  skip to previous word in command
    ctrl+up/down scroll
    ctrl+left  skip to previous word in command

## FINDSTR
   ::finds rows with "my" OR "search" in them  
   FINDSTR    "my search" a_file.txt  
   
   ::finds rows with "my search" in them
   FINDSTR /C:"my search" a_file.txt  

    Main Switches
    /B match pattern at beginning of row
    /E match pattern at end of row
    /R regex  e.g.   ".=any" "*=repeat prev" "[a-z]=range" "^=beginning of row" "$=end of row"
    

## Groups

To show membership of groups 

     1.  press windows key + r  
     2.  type     cmd     and press return  
     3.  in the console type      gpresult /R > %USERPROFILE%\Desktop\groups.txt  
     4.  View file groups.txt that should be on your desktop  




## Dir of Sub Dirs

    DIR C:\path /B /AD /S


## Escape Charachters

Use to break line

    Dir^
     Dir

NB no space after ^ and space on new line!    

Per Rob Vanderwoude @ https://www.robvanderwoude.com/escapechars.php
    Col1 To Escape 
    Col2 Sequence to use
    %	%%	 
    ^	^^	May not always be required in doublequoted strings, but it won't hurt
    &	^&
    <	^<
    >	^>
    |	^|
    '	^'	Required only in the FOR /F "subject" (i.e. between the parenthesis), unless backq is used
    `	^`	Required only in the FOR /F "subject" (i.e. between the parenthesis), if backq is used
    ,	^,	Required only in the FOR /F "subject" (i.e. between the parenthesis), even in doublequoted strings
    ;	^;
    =	^=
    (	^(
    )	^)
    !	^^!	Required only when delayed variable expansion is active
    "	""	Required only inside the search pattern of FIND
    \	\\	Required only inside the regex pattern of FINDSTR
    [	\[
    ]	\]
    "	\"
    .	\.
    *	\*
    ?	\?


## User ACL Functions  

### Show folders and subfolders of a user  

    icacls <folder>\*. /findsid "domain\username" /T /C /L  

*. = directory  
/T = recursive  
/C = Continue on Fail  
/L = Includes Symbolic Links  

### Remove User From Folder/Subfolders  

    icacls <folder> /remove "domain\username" /T /C   

/T = recursive  
/C = Continue on Fail  

NB No \ after folder name  


## HEAD
powershell -command "& {get-content \"c:\Temp\somefile.txt\" -first 10}"

## Change Directory

use cd or chdir to change directory

## HELP

type HELP for main help
use /? after a command for help on that command

## Copy

    :: use 
    copy "path from" "path to"  

    :: also see  
    xcopy /?
    robocopy /?
    
## Path

    :: displays the search path when looking for a file to execute
    path
    
## Set 

Set or shoe environmental variable(s)

    :: Show all environmental variables
    SET
    
    :: Set an environmental variable
    SET MYVAR=HELLO

    :: Set an environmental variable with a prompt
    SET /P MYVAR=Enter a Value for MYVAR 
    
    :: See a value (e.g. variable MYVAR) with 
    ECHO %MYVAR%
