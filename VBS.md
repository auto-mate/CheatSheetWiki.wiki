# VBS  
[Array](#array)  
[Common Classes](#common-classes)  
[Echo](#echo)  
[Excel](#excel)  
[Executable EXE file](#executable)  
[Sleep](#sleep)  
[Write To File](#write-to-file)  

## Array

    SomeArray = Array("A", "B", "C")
    SomeArrayLen = UBound(SomeArray)

## Common Classes

See Excel below for usage.  Click to see other [common classes](https://github.com/auto-mate/CheatSheetWiki/wiki/VBA#common-classes)  

## Echo

    wscript.echo "Hello World"

## Excel

    '# "Dim As" NOT Required

    Dim xlap
    Dim xlwb

    Set xlap = CreateObject("Excel.Application")
    Set xlwb = xlap.Workbooks.Add
    
    xlwb.ActiveSheet.Range("A1") = 10
    xlwb.ActiveSheet.Range("B1") = 10
    
    result = xlwb.ActiveSheet.Range("A1").Value + xlwb.ActiveSheet.Range("B1").Value
    
    MsgBox result, vbOKOnly
    
    Set xlwb = Nothing
    Set xlap = Nothing
    
## Executable

To Create an exe file  
1. Find current vbc.exe   
2. Go To vbc.exe path  
3. Execute the command line below  

swapping   

\\SomePathandInFile.vb for the vb script file  

and   

\\SomePathandOutFile.exe for the exe file you want to create  

    vbc.exe /t:exe /debug+ /optionstrict+ /out:\\SomePathandOutFile.exe \\SomePathandInFile.vb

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

