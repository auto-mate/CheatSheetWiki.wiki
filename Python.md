# Python

[Add No To String](#add-no-to-string)  
[Array](#array)  
[Calculator](#calculator)  
[Class](#class)  
[Comment](#comment)  
[Curl](#curl)  
[Dir Listing](#dir-listing)  
[File Read](#file-read)  
[File Write](#file-write)  
[For](#for)  
[Functions User](#functions-user)  
[If](#if)  
[Lambda](#lambda)  
[Notepad](#notepad)  
[Print](#print)  
[PyTorch](#pytorch)  
[SQL Server Connection](#sql-server-connection)  
[Strings](#strings)

## Calculator

Run with python3 /..path../pycalc.py  

pycalc.py file  

    #standalone calc  
    # Use Tkinter for python 2, tkinter for python 3  

    #import tkinter        (access classes A B C by tkinter.A tkinter.B tkinter.C)  
    #import tkinter as x   (access classes A B C by x.A x.B x.C)  
    #from tkinter import * (access classes A B C by A B C)  

    from tkinter import * # one is func  
    from tkinter import messagebox as mb  
    import tkinter as tk  # one is class    



    def mFEq():
        calcStr=StringVar()
        calcStr=mVar.get()
        #remove last 2 characters (print(calcStr[:-2]))
        calcVal=eval(calcStr)
        mVar.set(calcVal)

    def mF1():
        mVar.set("A Test String")

    def mF2():
        mVar.set(mNewText.get())
        return

    def mF3():
        pass

    def mF4():
        mVar.set("A Test String")

    def mFMn():
        mVar.set("A Test String")

    def mFClear():
       mVar.set("")
   
    def mFAdd(No):
        mVal= mVar.get()
        mVar.set(mVal+No)

    def fQuit():
        mOk =  mb.askyesno(title="Exit",message="Are you sure?")
        if mOk != 0:
            root.destroy()        
        return
	
    def fAbout():
        mb.showinfo(title="About pyCalc",message="A Simple Calculator Made in Python3\n By auto-mate :-)")

    #Make Window
    root=tk.Tk()
    root.title("PY Calc")

    #Menu
    root.myMenuBar = tk.Menu()

    root.myTopItem = tk.Menu(root.myMenuBar)
    root.myTopItem.add_command(label="Quit",command=fQuit,underline=0)
    root.myTopItem.add_command(label="About pyCalc",command=fAbout,underline=0)

    root.myMenuBar.add_cascade(label="Options",menu=root.myTopItem,underline=0)

    root.config(menu=root.myMenuBar)

    #Draw and Size
    root.grid()
    root.geometry('220x300+200+200')

    mVar=StringVar()
    mVar.set("0")

    c1=10
    c2=60
    c3=110
    c4=160

    rm1=240
    r0=190
    r1=140
    r2=90
    r3=40

    #Answer Bar
    root.myLabelResult=tk.Label(root,textvariable=mVar,anchor=tk.E,fg="#000000",bg="#ffffff",bd="1",font="-family arial -size 14 -overstrike 0 -underline 0 -slant roman")
    root.myLabelResult.place(x=10, y=5, height=30, width=200)

    #Row0
    root.myButton_00=tk.Button(root,text="0",width=2,command=lambda xNo="0":mFAdd(xNo),fg="black")
    root.myButton_00.place(x=c1, y=r0, height=50, width=50)

    myButton_Pt=Button(root,text=".",width=2,command=lambda xNo=".":mFAdd(xNo),fg="black")
    myButton_Pt.place(x=c2, y=r0, height=50, width=50)
    
    myButton_Eq=Button(root,text="=",width=2,command=mFEq,bg="lightgreen", fg="black")
    myButton_Eq.place(x=c3, y=r0, height=50, width=50)

    myButton_Pl=Button(root,text="+",width=2,command=lambda xNo="+":mFAdd(xNo),fg="black")
    myButton_Pl.place(x=c4, y=r0, height=50, width=50)

    #Row1
    myButton_01=Button(root,text="1",width=2,command=lambda xNo="1":mFAdd(xNo),fg="black")
    myButton_01.place(x=c1, y=r1, height=50, width=50)

    myButton_02=Button(root,text="2",width=2,command=lambda xNo="2":mFAdd(xNo),fg="black")
    myButton_02.place(x=c2, y=r1, height=50, width=50)
    
    myButton_03=Button(root,text="3",width=2,command=lambda xNo="3":mFAdd(xNo),fg="black")
    myButton_03.place(x=c3, y=r1, height=50, width=50)

    myButton_Mn=Button(root,text="-",width=2,command=lambda xNo="-":mFAdd(xNo),fg="black")
    myButton_Mn.place(x=c4, y=r1, height=50, width=50)

    #Row2
    myButton_04=Button(root,text="4",width=2,command=lambda xNo="4":mFAdd(xNo),fg="black")
    myButton_04.place(x=c1, y=r2, height=50, width=50)

    myButton_05=Button(root,text="5",width=2,command=lambda xNo="5":mFAdd(xNo),fg="black")   
    myButton_05.place(x=c2, y=r2, height=50, width=50)
    
    myButton_06=Button(root,text="6",width=2,command=lambda xNo="6":mFAdd(xNo),fg="black")
    myButton_06.place(x=c3, y=r2, height=50, width=50)

    myButton_Tm=Button(root,text="x",width=2,command=lambda xNo="*":mFAdd(xNo),fg="black")
    myButton_Tm.place(x=c4, y=r2, height=50, width=50)

    #Row3
    myButton_07=Button(root,text="7",width=2,command=lambda xNo="7":mFAdd(xNo),fg="black")
    myButton_07.place(x=c1, y=r3, height=50, width=50)

    myButton_08=Button(root,text="8",width=2,command=lambda xNo="8":mFAdd(xNo),fg="black")
    myButton_08.place(x=c2, y=r3, height=50, width=50)
    
    myButton_09=Button(root,text="9",width=2,command=lambda xNo="9":mFAdd(xNo),fg="black")
    myButton_09.place(x=c3, y=r3, height=50, width=50)

    myButton_Dv=Button(root,text="/",width=2,command=lambda xNo="/":mFAdd(xNo),fg="black")
    myButton_Dv.place(x=c4, y=r3, height=50, width=50)

    ###Row-1
    myButton_Cl=Button(root,text="Clear",width=2,command=mFClear,bg="orange",fg="black")
    myButton_Cl.place(x=c1, y=rm1, height=40, width=200)

    root.mainloop()

## if  

    if 1==2:
        print "1=2"
    elif 1==4:
        print "1=4"
    else:
        print "1<>2 AND 1<>4"

## Print  

    Print "OK"
    x=20
    Print x
    # COMMENT x Not X

## Notepad  

    # import statements #
    import tkinter as tk
    import tkinter.filedialog
    import tkinter.messagebox as messagebox


    # functions #
    def about():
        # demo messagebox #    
        messagebox.showinfo(
            "About","Simple Text Editor\n" +
            "in python3/tkinter\n" +
            "by AH")
        pass # pass does nothing

    def clear():
        text.delete('1.0','end')  #'1.0' = first char , end = last


    def nonCom():
        print("noCom") # test function returns nothing

    def openFile():
        # use file dialoge and commented out message box #
        oFl = tkinter.filedialog.askopenfile()
        #messagebox.showinfo("Selection","Selected " +  oFl.name)
        fStr = oFl.read()
        clear() 
        text.insert('1.0', fStr) # insert text at row 1 pos 0
        pass # not required just null

    def quitApp():
        root.destroy() # closes app

    def saveFile():
        # use file dialoge and message box #
        sFl = tkinter.filedialog.asksaveasfile()
        if sFl:
            sFl.write( text.get('1.0','end') ) # row 1 char 0 to end minus 0 chars
            sFl.close()
            messagebox.showinfo("Selection","Saved as  " +  sFl.name)

    # create main window #
    root = tk.Tk()

    # add window title and python icon edit for your location #
    root.title("AH Text Editor")
    root.iconbitmap(r'c:\Program Files (x86)\Microsoft Visual Studio\Shared\Python36_64\DLLs\py.ico')

    # create menu and submenu objects # 
    menu       = tk.Menu( root )  # master menu item
    menuFile   = tk.Menu( menu )  # first item for menu
    menuClear  = tk.Menu( menu )  # 2nd   item for menu
    menuAbout  = tk.Menu( menu )  # 3rd   item for menu

    # add sub menus as cascade type #
    menu.add_cascade ( menu  = menuFile,  label = "File"  )    # add menus
    menu.add_cascade ( menu  = menuClear, label = "Clear"  )   # as cascade
    menu.add_cascade ( menu  = menuAbout, label = "About" )    # type

    # add options to cascade as list and command #
    menuFile.add_command(   label = "Save File",  command = saveFile )  # add item to File  cascade and add command
    menuFile.add_command(   label = "Open File",  command = openFile )  # add item to File  cascade   "   "     "
    menuFile.add_command(   label = "Quit",       command = quitApp  )  # add item to File  cascade   "   "     "
    menuClear.add_command(  label = "Clear",      command = clear    )  # add item to Clear cascade   "   "     "
    menuAbout.add_command(  label = "About",      command = about    )  # add item to About cascade   "   "     "

    # set the menu #
    root['menu'] = menu  # bind the menu to the window

    # add a label and text box using pack #
    label_1 = tk.Label( root, width = 92  , padx = 0, height = 1, 
                              background = "#333", foreground = "#eee", 
                              text = "S I M P L E   D A R K   T H E M E D   T E X T   E D I T O R")
    label_1.pack()

    text = tk.Text(root, background = "#444", foreground="#ddd")
    text.pack()

    # add status bar
    status = tk.Label(root, text="status:", bd=1, relief=tk.SUNKEN, anchor=tk.W) 
    status.pack(side=tk.BOTTOM, fill=tk.X) 


    # start window loop #
    root.mainloop()


## Curl
In Spyder or VSC use data. to see attributes after line.   data = requests.get(url)

    #prints HTML of "http://.........."
    import requests
    url = "http://.........."
    data = requests.get(url)
    print(data.content)

## Dir Listing

    import glob
    n = glob.glob("c:/....../*.txt")

    for x in n:
        print(x) 

## File Read  

Read 9 Characters

    f = open("C:/temp/test.tmp", "r")  
    print(f.read(9))  
    f.close()  

Read Each Line

    f = open("C:/temp/test.tmp", "r")  
    for x in f:  
        print(x)  
    f.close()  


## File Write  
    #write new or Overwrite    
    f = open("C:/temp/pythonTest.txt", "w")    
    f.write("Add Data\n")    
    f.close()    

    #write new or append    
    f = open("C:/temp/pythonTest.txt", "a")    
    f.write("Add Data\n")    
    f.close()    

## Add No To String  

    print("Number Is £" + str(100.40))

## SQL Server Connection

    import pyodbc  
    conn = pyodbc.connect('Driver={SQL Server};'  
                          'Server=<SERVERNAME>;'  
                          'Database=<DATABASENAME>;'  
                          'Trusted_Connection=yes;')  

    cursor = conn.cursor()  
    
    cursor.execute("SELECT * FROM dbo.<TABLENAME>")  
    
    for row in cursor:  
      out = ""  
      delim = ""  
      counter = 0  
      for field in row:  
          counter = counter + 1  
          if counter > 1:  
            delim = ","  
          out = out + delim  + field  
      print(out)  

## For  

range

    for i in range(5, 8):
        print(i, i ** 2)

iterate array

    x= [1,2,3,4]

    for i in x:
      print(i, i ** 2)

## Array

    x= [1,2,3,4]

## Functions User  

    def printIT(a):  
      print(a)  
      pass  


    printIT("OK")  


## Lambda

    valPlus99 = lambda inVal : inVal + 99
    print(valPlus99(1))

## Class  

    class Shopping:
      def __init__(self, item, shop):
        self.item = item
        self.shop = shop

      def shoppingInfo(self):
        print("Get " + self.item + " from " + self.shop)

    Shop1 = Shopping("Cheese", "BestShopping Ltd")
    Shop1.shoppingInfo()

##  Comment

    # for single line

    """
    Multiline
    Comment
    """
## Strings  

    x = "a"
  

## PyTorch

    # From https://www.analyticsvidhya.com/blog/2019/09/introduction-to-pytorch-from-scratch/
    # Using python 3.7.3
    # With torch-1.3.1+cpu-cp37-cp37m-win_amd64.whl 
    #      torchvision-0.4.2+cpu-cp37-cp37m-win_amd64.whl
    #     (converted to .zip and extracted to C:\Users\...\AppData\Local\Continuum\anaconda3\Lib\site-packages )

    import numpy as np
    import torch
    a=np.array(1) 
    b=torch.tensor(1)
    print(a)
    print(b)

    print("---------------------------------------")

    print(type(a)) 
    print(type(b))

    print("---------------------------------------")

    # initializing two arrays
    a = np.array(2)
    b = np.array(1)
    print(a,b)

    print("---------------------------------------")

    # addition
    print(a+b)

    # subtraction
    print(b-a)

    # multiplication
    print(a*b)

    # division
    print(a/b)

    print("---------------------------------------")

    # initializing two tensors
    a = torch.tensor(2)
    b = torch.tensor(1)
    print(a,b)

    print("---------------------------------------")

    # addition
    print(a+b)

    # subtraction
    print(b-a)

    # multiplication
    print(a*b)

    # division
    print(a/b)

    print("---------------------------------------")

    # matrix of zeros
    a = np.zeros((3,3))
    print(a)
    print(a.shape)

    print("---------------------------------------")

    # matrix of zeros
    a = torch.zeros((3,3))
    print(a)
    print(a.shape)

    print("---------------------------------------")

    # setting the random seed for numpy
    np.random.seed(42)
    # matrix of random numbers
    a = np.random.randn(3,3)
    a

    print(a)

    print("---------------------------------------")

    # setting the random seed for pytorch
    torch.manual_seed(42)
    # matrix of random numbers
    a = torch.randn(3,3)
    print(a)

    print("---------------------------------------")

    # setting the random seed for numpy and initializing two matrices
    np.random.seed(42)
    a = np.random.randn(3,3)
    b = np.random.randn(3,3)

    print("---------------------------------------")

    # matrix addition
    print(np.add(a,b), '\n')

    # matrix subtraction
    print(np.subtract(a,b), '\n')

    # matrix multiplication
    print(np.dot(a,b), '\n')

    # matrix multiplication
    print(np.divide(a,b))

    print("---------------------------------------")

    # original matrix
    print(a, '\n')

    # matrix transpose
    print(np.transpose(a))

    print("---------------------------------------")

    # setting the random seed for pytorch and initializing two tensors
    torch.manual_seed(42)
    a = torch.randn(3,3)
    b = torch.randn(3,3)

    print("---------------------------------------")

    # matrix addition
    print(torch.add(a,b), '\n')

    # matrix subtraction
    print(torch.sub(a,b), '\n')

    # matrix multiplication
    print(torch.mm(a,b), '\n')

    # matrix division
    print(torch.div(a,b))

    print("---------------------------------------")

    # original matrix
    print(a, '\n')

    # matrix transpose
    print(torch.t(a))

    print("---------------------------------------")

    # initializing two tensors
    a = torch.tensor([[1,2],[3,4]])
    b = torch.tensor([[5,6],[7,8]])
    print(a, '\n')
    print(b)

    print("---------------------------------------")

    # concatenating vertically
    print(torch.cat((a,b)))

    print("---------------------------------------")

    # concatenating horizontally
    print(torch.cat((a,b),dim=1))

    print("---------------------------------------")

    # setting the random seed for pytorch
    torch.manual_seed(42)
    # initializing tensor
    a = torch.randn(2,4)
    print(a)
    print(a.shape)

    print("---------------------------------------")

    # reshaping tensor
    b = a.reshape(1,8)
    print(b)
    b.shape

    print("---------------------------------------")

    # initializing a numpy array
    a = np.array([[1,2],[3,4]])
    print(a, '\n')

    # converting the numpy array to tensor
    tensor = torch.from_numpy(a)
    print(tensor)

    print("---------------------------------------")

    # initializing a tensor
    a = torch.ones((2,2), requires_grad=True)
    print(a)

    print("---------------------------------------")

    # performing operations on the tensor
    b = a + 5
    c = b.mean()
    print(b,c)

    print("---------------------------------------")

    # back propagating
    c.backward()

    # computing gradients
    print(a.grad)

    print("---------------------------------------")

    # importing the optim module
    from torch import optim

    # adam
    ## adam = optim.Adam(model.parameters(), lr=learning_rate)

    # sgd
    ## SGD = optim.SGD(model.parameters(), lr=learning_rate)

