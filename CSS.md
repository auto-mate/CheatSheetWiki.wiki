# CSS
[Box](#box)
[Classes](#classes)
[Elements](#elements)

## Elements

examples

    table {table-layout: fixed;}
    th {background-color:white;color:black;}
  

## Classes

examples

    .SomeClass1 {visibility:collapse;}  
    .SomeClass2 {width:9%;margin-bottom:10px;padding:5px;text-align:center;}
  
    .SomeClass2:hover {border:1px solid;font-size: 10px;}

    .SomeClass3: {position:relative;z-index:99; }
    .SomeClass3: {position:fixed; }
    .SomeClass3: {position:absolute;top:10px;left:10px;}

## Box  

Simple Box where the main Div is positioned absolutely and relative items inside move with the main box

    <div style="position:absolute;top:10px;left:10px;border:solid;width:150px;height:150px;">  
      <div style="position:relative;width:100%;text-align:center;border-bottom:solid;background-color:red;color:white;">  
        TITLE  
      </div>  
      <div style="position:relative;width:100%;text-align:left;">  
        Content<br>  
        etc........  
      </div>  
    </div>  


