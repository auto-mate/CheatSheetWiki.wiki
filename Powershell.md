# Powershell

* [Close all ie browsers](#close-all-ie-browsers)
* [Close_JS_Message](#close-js-message)
* [Drive Space](#drive_space)
* [Form - Simple](#form---simple )
* [Functions](#functions)
* [Open A File And Read Lines](#open-a-file-and-read-lines)
* [Open File and Read (Skip N Lines)](#open-file-and-read-skip-n-lines)
* [Open File and Read (Skip X Lines :: Read Only First Y Lines)](#open-file-and-read-skip-x-lines--read-only-first-y-lines)
* [Open File and Read (Skip X Lines :: Read Only First Y Lines :: Ignore Lines Matching a Simple Pattern)](#open-file-and-read-skip-x-lines--read-only-first-y-lines--ignore-lines-matching-a-simple-pattern)
* [Parse Text](#parse-text)

## Drive Space

    $z=[system.io.driveinfo]("C:\")
    $z.TotalFreeSpace/(1024*1024*1024) # OR write-host  ($z.TotalFreeSpace/(1024*1024*1024))

## Form - Simple 


    # Create New Form
    $frm= New-Object system.windows.forms.form

    # Create New Button
    $button=New-Object system.windows.forms.button

    # Set Button Features
    $button.top=50
    $button.left=50
    $button.text="Close"
    $button.name="Button_No_01"

    # Add Button To Form
    $frm.controls.add($button)

    # Add Click Action To Button
    $Button.Add_Click({[System.Windows.Forms.MessageBox]::Show("Hello World." , "Dialog Box")})

    # Display Form
    $frm.showdialog()

## functions

    function SquareIt($x) {
        return $x * $x;
    }

    function DoubleIt($x) {
        return $x + $x;
    }


    SquareIt(4)
    DoubleIt(16)

## Open A File And Read Lines

    $file='C:\temp\file.txt'  
    $reader = New-Object -TypeName System.IO.StreamReader -ArgumentList $file  
    while ($x=$reader.readline()) {  
      echo $x   #  "OR" Write-Host $x  
    }  

## Open File and Read (Skip N Lines)

    Function Read-File-SkipFirstrows {  
    
    Param([string]$fileName,[int]$skipRows)      

    Process  
    {  
        $FileReader = New-Object System.IO.StreamReader($fileName)  
        [int]$rowNo = 1  

        while (($row = $FileReader.Readline()) -ne $null)  
        {  
            if ($rowNo -ge $skipRows)  
            {  
                Write-Host $rowNo.ToString() $row  
            }  
            $rowNo=$rowNo + 1  
        }  
    
        $FileReader.Dispose()  
      }  
    }  

    Read-File-SkipFirstrows -file "C:\temp\xxxxxxx.txt" -skip 2

## Open File and Read (Skip X Lines :: Read Only First Y Lines)

    Function Read-File-SkipFirst_X_Rows_ShowFirst_Y_YRows {
        
        Param([string]$fileName,[int]$skipRows,[int]$first)
        
        Process
        {
            $FileReader = New-Object System.IO.StreamReader($fileName)
            [int]$rowNo = 1
    
            while (($row = $FileReader.Readline()) -ne $null)
            {
                if ($rowNo -ge $skipRows)
                {
                    Write-Host $rowNo.ToString() $row
                }
                $rowNo=$rowNo + 1
                if ($rowNo -gt $first) {break;}
            }

            $FileReader.Dispose()
        }
    }

    Read-File-SkipFirst_X_Rows_ShowFirst_Y_YRows -file "C:\temp\xxxxx.txt" -skip 10 -first 20


##  Open File and Read (Skip X Lines :: Read Only First Y Lines :: Ignore Lines Matching a Simple Pattern)

    Function Read-File-SkipFirst_X_Rows_ShowFirst_Y_YRows {
    
        Param([string]$fileName,[int]$skipRows,[int]$first,[String]$StringToExclude)
    
        Process
        {
            $FileReader = New-Object System.IO.StreamReader($fileName)
            [int]$rowNo = 1
    
            while (($row = $FileReader.Readline()) -ne $null)
            {
                if ($rowNo -ge $skipRows -and  ($row | select-string -pattern  $StringToExclude -simplematch) -eq $null  )
                {
                    Write-Host $rowNo.ToString() $row
                }
                $rowNo=$rowNo + 1
                if ($rowNo -gt $first) {break;}
            }
        
        }
    }

    Read-File-SkipFirst_X_Rows_ShowFirst_Y_YRows -file "C:\temp\xxxxxxxx.txt" -skip 10 -first 100 -StringToExclude "|------------------------------"



## Close all ie browsers 


    <#
    Close all ie browsers 
    #>

    $signature = @"
      [DllImport("user32.dll")] 
      public static extern IntPtr FindWindow(string lpClassName, string lpWindowName);
    "@

    $FindWindowAPI   = Add-Type -memberDefinition $signature -name "Win32FindWindow"      -namespace Win32Functions -passThru


    Write-Host "Killing IE"

    $ieProcs=Get-Process iexplore

    while ($ieProcs -ne $null) {
      if((Get-Process iexplore).count -gt 1 ){
        Write-Debug "Stopping " $ieProcs[0].Id  
        Stop-Process -Id $ieProcs[0].Id}
      else {
        Write-Debug "Stopping " $ieProcs.Id  
        Stop-Process -Id $ieProcs.Id}
      $ieProcs=Get-Process iexplore
    }

    Write-Host "Killed IE(s)"


    start-process "Powershell" -ArgumentList  "-ExecutionPolicy Bypass -file C:\.....\Close_JS_Message.ps1"

    $ie = new-object -ComObject "InternetExplorer.Application"
    $ie.visible = $false
    $requestUrl = "http://webaddress...."
    $ie.navigate2($requestUrl)

    start-sleep -seconds 5

    $ie | Get-Member

    start-sleep -seconds 5

    $ie.visible = $true

    return

  
    # while($ie.Busy) { Start-Sleep -Milliseconds 100 }  
    # $doc = $ie.Document  
    # $doc.getElementsByTagName("input") | % {  
    #    if ($_.id -ne $null){  
    #        if ($_.id.Contains($buttonIdFragment)) { $btn = $_ }  
    #        if ($_.id.Contains($acceptTermsInputFragment)) { $at = $_ }  
    #        if ($_.id.Contains($passwordIdFragment)) { $pwd = $_ }  
    #        if ($_.id.Contains($userIdFragment)) { $user = $_ }  
    #    }  
    # }  
    # $user.value = "<user name="" here="">"  
    # $pwd.value = "<password here="">"  
    # $at.checked = "checked"  
    # $btn.disabled = $false  
    # $btn.click()  

## Parse Text

    $toParse = "123,45,OK,31,70,FAIL,2"
    $l=$toParse.split(",")

    for ($n = 0 ;$n -lt $l.length;$n++) {
      Write-Host $l[$n]
    }


  
## Close_JS_Message

    <#

    Waits until
    Dialog With Title "Message from webpage" is found and closes it!

    #>


    $sig1=@'
    [DllImport("user32.dll")]
    public static extern IntPtr FindWindow(String sClassName, String sAppName);
    '@

    $sig2=@'
    [DllImport("user32.dll", SetLastError=true)]
    public static extern IntPtr SetForegroundWindow(IntPtr hWnd);
    '@

    $SS1 = Add-Type -Namespace Win32 -Name Funcs3 -MemberDefinition $sig1 -PassThru
    $SS2 = Add-Type -Namespace Win32 -Name Funcs4 -MemberDefinition $sig2 -PassThru
  
    $hwnd = $SS1::FindWindow('#32770', "Message from webpage") 

    While ($SS1::FindWindow('#32770', "Message from webpage") -eq 0) {
        $hwnd = $SS1::FindWindow('#32770', "Message from webpage") 
    }


    Add-Type -AssemblyName System.Windows.Forms
    $SS2::SetForegroundWindow($hwnd -as [long]);

    [System.Windows.Forms.SendKeys]::SendWait('~');

