format  

    let  
       b=a,  
       c=amended(b)  

     in 
       b  

concat  

To make 'OK'...  

    x = "'" & "OK" & "'",  

sample  


    let

        PSource = Excel.CurrentWorkbook(){[Name="SomeTableName"]}[Content],
        Param= Text.From(PSource[SomeFieldName]{0}), // Record 0 Counting from 0

        Param2 =   
                  if Param="OptionalValueInParam01"  then "'SomeValueForParam2'" // Notes as required
            else  if Param="OptionalValueInParam02"  then "'SomeValueForParam2'" // Notes as required
            else  if Param="OptionalValueInParam03"  then "'SomeValueForParam2'" // Notes as required
            else  if Param="OptionalValueInParam04"  then "'SomeValueForParam2'" // Notes as required
            else  if Param="OptionalValueInParam05"  then "'SomeValueForParam2'" // Notes as required
            else "'','',''",

       Source = Sql.Database("SERVER", "DATABASE NAME", [Query="SELECT ..... FROM ....	WHERE .... IN  (" &Param2& ")"]),
    in
       Source



