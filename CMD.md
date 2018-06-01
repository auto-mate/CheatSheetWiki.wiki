# CMD

* [Clip](#clip)
* [FOR List](#for_list)
* [IF](#if)
* [Joining Commands](#multipart-commands)
* [Pipes](#pipes)
* [Prompt - Changing](#prompt)
* [Redirect Output](#redirect)
* [Substring](#substring)
* [Sleep](#sleep)
* [Taskkill](#taskkill)
* [WMIC](#wmic)
* [Useful Commands](#useful-commands)
* [Variables Set](#variables-set)

### FOR List
NB Single % at prompt %% in bat file  

    FOR %%t IN (a b c d) DO (Echo %%t & Echo OK)  

Update SET Variable From Counter Loop and In List Loop (Sends Value TO Subroutine) [In a bat file]

    REM Counts FROM 2 to 56 interval of 1 & Calls :SubroutineOne with variable %%x OR %1 when it is in the sub
    REM ######################################################################################################
    FOR /L %%x IN (2,1,56) DO CALL :SubroutineOne %%x
    SET SQL=USE Database; CREATE TABLE Database.dbo.%TEMPTABLE% ([1] Varchar(MAX) %SQL% )

    REM Chooses Items in List & Calls :SubroutineTwo with variable %%i OR %1 when it is in the sub
    REM ##########################################################################################
    FOR %%i in (6,7,8,35,36,39,40,48,49,50,51,52,53,54,55) DO CALL :SubroutineNegVals %%i

    goto:eof

    :SubroutineOne
       SET SQL=%SQL% ,[%1] varchar(max)
       ::  goto:eof is like end of file or end of subroutine!
       goto:eof

    :SubroutineTwo
       sqlcmd -S SERVER\SQLEXPRESS -E -Q "update Database.dbo.TABLEname SET [%1]='A Value' WHERE [%1]='Some Criteria'"
       sqlcmd -S SERVER\SQLEXPRESS -E -Q "update Database.dbo.TABLEname	SET [%1]= replace([%1],' ','')"
       goto:eof




## IF

    IF [NOT] string1==string2 (  
      CMD1....   
    ) ELSE (  
      CMD2....  
    )  

    IF DEFINED variable cmd
    IF string1 comp string2 cmd
    comp values EQU NEQ LSS LEQ GTR GEQ

    /I case insensitive
       
    
### Multipart Commands  

    & (Runs multiple commands e.g. "DIR & PAUSE")  
    ^ (Allows multiple lines  e.g. "DIR & ^"   )
      (2nd line..................  "more? DIR" )  [Runs 2 Dir Listings]

### Prompt  

    Prompt $P$G creates std prompt _"drive:\path...>"_  **WHERE** $P=Path $G =>

### Redirect

    _COMMAND_ 1> newfile.txt = STDOUT to newfile.txt  

    _COMMAND_ 2> errfile.txt = STDERR to errfile.txt

### VARIABLES SET

    SET X=SOMETHING
    REM Substitue as follows
    ECHO %X%

### Substring

    REM Echos THING
    SET X=SOMETHING
    ECHO %X:~4,5%

## Pipes  

Below will return all lines in directory listing containing "txt"

    DIR | FINDSTR /C:"txt"  

Below will return all lines of tasks containing "iexplore"  

    TASKLIST | find "iexplore"  

##  Taskkill

Kill a PID  with /T terminate child processes and /F Force

    Taskkill /PID 1234 /T /F

Kill all where FI (filter) equals 'iexplore.exe*'  

taskkill /F /FI "Imagename eq iexplore.exe*"  

## WMIC  

Additional Info Data Source and Actions  

## Sleep  

Sleep for 15 Seconds  [NB May need to use START For Prior Command to get command to run as Sync]

    C:\Windows\...\sleep.exe 15  

## Clip

Copies to clipboard  

    clip < file.txt  

Or  

    dir | clip    

## Useful Commands

    charmap (window of fonts showing each letter)
    timeout.exe /T Secs (Waits Seconds)  

    