#VBS

[Write To File](#write-to-file)  

## Write To File

    Filename="SomeTextFile.txt"
    SomeVar="Some Data"

    Set filesys = CreateObject("Scripting.FileSystemObject")
    Set file = filesys.openTextFile(Filename, 8)
    file.writeline (SomeVar & ",")
    Set file = Nothing
    Set filesys = Nothing