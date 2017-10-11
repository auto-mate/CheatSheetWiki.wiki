# CMD

* [FOR List](#for_list)
* [IF](#if)
* [Joining Commands](#multipart_commands)
* [Prompt - Changing](#prompt)
* [Redirect Output](#redirect)
* [Substring](#substring)

### FOR List
NB Single % at prompt %% in bat file  

    FOR %%t IN (a b c d) DO (Echo %%t & Echo OK)  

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

    & (Runs multiple commands eg "DIR & PAUSE")  

### Prompt  

    Prompt $P$G creates std prompt _"drive:\path...>"_  **WHERE** $P=Path $G =>

### Redirect

    _COMMAND_ 1> newfile.txt = STDOUT to newfile.txt  

    _COMMAND_ 2> errfile.txt = STDERR to errfile.txt

### SET

    SET X=SOMETHING
    REM Substitue as follows
    ECHO %X%

### Substring

    REM Echos THING
    SET X=SOMETHING
    ECHO %X:~4,5%

