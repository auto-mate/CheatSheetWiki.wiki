# VBS  
[Array](#array)  
[Echo](#echo)  
[Excel](#excel)  
[Sleep](#sleep)  
[Write To File](#write-to-file)  

## Array

    SomeArray = Array("A", "B", "C")
    SomeArrayLen = UBound(SomeArray)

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

