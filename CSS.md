# CSS
[Box](#box)
[Classes](#classes)
[Elements](#elements)
[Selectors](#selectors)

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


## Selectors

    Universal selector *
      Selects all elements. (NB namespaces can be used)
      Syntax: * 
      Example: * will match all the elements of the document.

    Type selector div
      Selects all elements that have the given node name.
      Syntax: elementname
      Example: input will match any <input> element.

    Class selector  .class
      Selects all elements that have the given class attribute.
      Syntax: .classname
      Example: .index will match any element that has a class of "index".

    ID selector #id
      Selects item with this id attribute. 
      Syntax: #idname
      Example: #toc will match the element that has the ID "toc".

    Attribute selector [anAtt]
      Selects all elements that have the given attribute.
      Syntax: [attr] [attr=value] [attr~=value] [attr|=value] [attr^=value] [attr$=value] [attr*=value]
      Example: [autoplay] will match all elements that have the autoplay attribute set (to any value).

Grouping selectors

    Selector list ,
    The , selects all the matching nodes.
    Syntax: A, B
    Example: div, span will match both <span> and <div> elements.

Combinations (combinators)
 
    Descendant " "
      The   (space) combinator selects nodes that are descendants of the first element.
      Syntax: A B
      Example: div span will match all <span> elements that are inside a <div> element.
   
    Child >
      The > combinator selects nodes that are direct children of the first element.
      Syntax: A > B
      Example: ul > li will match all <li> elements that are nested directly inside a <ul> element.

    General sibling combinator
      The ~ combinator selects siblings. This means that the second element follows the first (though not necessarily immediately), and both share the same parent.
      Syntax: A ~ B
      Example: p ~ span will match all <span> elements that follow a <p>, immediately or not.

    Adjacent sibling combinator
      The + combinator selects adjacent siblings. This means that the second element directly follows the first, and both share the same parent.
      Syntax: A + B
      Example: h2 + p will match all <p> elements that directly follow an <h2>.

    Column combinator 
      The || combinator selects nodes which belong to a column.
      Syntax: A || B
      Example: col || td will match all <td> elements that belong to the scope of the <col>.

Pseudo

    Pseudo classes
      The : pseudo allow the selection of elements based on state information that is not contained in the document tree.
      Example: a:visited will match all <a> elements that have been visited by the user.

    Pseudo elements
      The :: pseudo represent entities that are not included in HTML.
      Example: p::first-line will match the first line of all <p> elements.
