# Regex

* [Basics](#basics)  
* [Special](#special_commands)  
* [Lookahead](#lookahead)  

## Basics

`1 matches 1  `  
`* matches preceding char/group "0" or more times  `  
`+ matches preceding char/group "1" or more times  `  
`? matches preceding char/group "0" or "1" times  `  
`\ escape e.g. if you want to match *  `  
`. any character`  
`^ beginning of line`  
`$ end of line`  
`{4}   matches preceding char/group 4 times`  
`{4,}  matches preceding char/group 4 or MORE times`  
`{4,6} matches preceding char/group 4 to 6 times`  
`[] any item inside once`  
`[e-s] lowercase e-s once `  
`[a-zA-Z] all letters once`  
`[a-zA-Z0-9] all letters and numbers once`  
`[a-zA-Z0-9]{4} all letters and numbers 4 times e.g. 1aff AB12 AAAA eeee etc`  
`[a-z&] one of all lowercase letters and & once`  


## Special Commands
`New Line \n`  
`Tab \t`  
`Null \0`  
`Whitespace \s`  
`NON Whitespace \S`  
`digit \d`  
`NON digit \D`  
`word \w`  
`NON word \W`  
`Hex 2 \xYY`  
`Hex 4 \xYYYY`  

`[[:alnum:]]  `  
`[[:alpha:]]  `  
`[[:ascii:]]  `  
`[[:blank:]]  `  
`[[:cntrl:]]  `  
`[[:digit:]]  `  
`[[:graph:]] - visible  `  
`[[:lower:]]`  
`[[:print:]]`  
`[[:punct:]]`  
`[[:space:]]`  
`[[:upper:]]`  
`[[:word:]]`  
`[[:xdigit:]] - hex`  
`[[:<:]] - word start`  
`[[:>:]] - word end`  

## Lookahead

`foo(?=bar) matches foo in foobar but not in foodoo`  
`foo(?!bar) matches foo in foodoo but not in foobar`  

