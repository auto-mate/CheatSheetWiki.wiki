# VBS  
[Array](#array)  
[Echo](#echo)  
[Sleep](#sleep)  
[Write To File](#write-to-file)  

## Array

    SomeArray = Array("A", "B", "C")
    SomeArrayLen = UBound(SomeArray)

## Echo

    wscript.echo "Hello World"

## Sleep

e.g. 2 Seconds
  
    wscript.sleep (2000)

## Write To File

    Filename="SomeTextFile.txt"
    SomeVar="Some Data"

    Set filesys = CreateObject("Scripting.FileSystemObject")
    Set file = filesys.openTextFile(Filename, 8)
    file.writeline (SomeVar & ",")
    Set file = Nothing
    Set filesys = Nothing

