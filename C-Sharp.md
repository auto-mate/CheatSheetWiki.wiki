## C Sharp

[Basic DLL](#basic-dll)  
[CurlIsh](#curlish)  
[Directory List Recursive](#directory-list-recursive)  
[Excel Example](#excel-example)  
[File List Recursive](#file-list-recursive)  
[Forms From Form Project Debug Help](#forms-from-form-project-debug-help)  
[Forms From Scratch](#forms-from-scratch)  
[Message Box](#message-box)  
[Multiple Code Files](#multiple-code-files)  
[Selenium Example](#selenium-example)  
[Text Box And Rich Text Box](#text-box-and-rich-text-box)  

## Basic DLL

VS2015

1. In VS 2015 Start a "New Project" as a C# Classic Class Library  
2. Rename The NameSpace/Class as desired
3. Add functions e.g. e.g. public static int fName() {...; return n;}  
4. In "Solution Explorer" right click "Add" and "New Project" and "Test" and "Unit Test Project"  
5. In "Solution Explorer" under "New Test Project" right click Add Ref (add the ClassLib we made)  
6. Add code under "public void TestMethod()" NB Console.write() or similar to see results   
7. Test > Run > All Tests  to test the dll

****Class1.cs  

    using System;  
    using System.Collections.Generic;  
    using System.Linq;  
    using System.Text;  
    using System.Threading.Tasks;  

    namespace My_NA  
    {
        public class My_CL
        {
            public static int retTen()
            {
                return 10;
            }
        }
    }


****UnitTest1.cs  


    using System;  
    using Microsoft.VisualStudio.TestTools.UnitTesting;  

    //UTP Named on Creating Test  
    namespace UTP  
    {  
        [TestClass]  
        public class UnitTestMy //Edited to UnitTestMy  
        {  
            [TestMethod]  
            public void TestMethod1()  
            {  
                int z=My_NA.My_CL.retTen();  
                Console.Write(z);  
            }  
        }  
    }  


## Directory List Recursive


    void Main()
    {
    	RecDir("C:\\TEMP");  // Directory To Walk
    }

    void RecDir(string root) {
	
	foreach (string dir in  System.IO.Directory.EnumerateDirectories(root))
            {				
		try {RecDir(dir);}  // Skips Unauthorised Access Error
		catch {}
		Console.WriteLine(dir);
            }
    }


## Excel Example

    using System;  
    using System.Collections.Generic;  
    using System.Linq;  
    using System.Text;  
    using System.Threading.Tasks;  
    using Microsoft.Office.Core;  
    using Microsoft.Office.Interop;  
    using Microsoft.Vbe.Interop;  

    namespace CS_Excel  
    {  
        class Program  
        {  
            static void Main(string[] args)  
            {  

                Microsoft.Office.Interop.Excel.Application xls = new Microsoft.Office.Interop.Excel.Application();  
                xls.Application.Visible = true;  
                System.Threading.Thread.Sleep(7000);  
                xls.Application.Workbooks.Open("C:\\users\\username\\desktop\\someFile.xlsx");  
                xls.Workbooks.Close();  
                xls.Application.Quit();  

            }  
        }  
    }  


## File List Recursive  

Based on Extending Directory  List Recursive  

    void Main()
    {
        RecDir("C:\\TEMP");
    }

    void RecDir(string root) {
	
        foreach (string dir in  System.IO.Directory.EnumerateDirectories(root))
        {				
            try {RecDir(dir);}
            catch {}
            DirFileList(dir);
         }

    }

    void DirFileList(string dir) {
	
        foreach (string fName in  System.IO.Directory.EnumerateFiles(dir))
        {							
            Console.WriteLine(fName);
         }

    }



## Forms From Scratch  

    using System;
    using System.Drawing; // ** Required For Color

    // ### If Console Type App then Change to Windows App in Properties and re build! Hides Terminal ###
    namespace ConsoleApplication // ** Here Originally set up as Console App.[default name]
    {    

        class Program
        {

            // ### Create a Class with Preset Colours for App [Here Its Just The Exit Button] ###
            public class AppColors {
                public Color Exit_Fore = Color.Black;
                public Color Exit_Back = Color.LightGray;
            }


            // ### Main Entry Point [Note String[] and args] ###
            static void Main(string[] args)
            {

                // ### Create Object "Ob" containing App Colors ###
                AppColors Ob = new AppColors();


                // ### Make New Form ###
                System.Windows.Forms.Form frm = new System.Windows.Forms.Form();

                // ### Make New Button Set Details and Add to Form ###
                System.Windows.Forms.Button btn1 = new System.Windows.Forms.Button();
                btn1.Text = "Exit";
                btn1.Left = 100;
                btn1.Top = 100;
                btn1.Width = 150;
                btn1.Height = 50;
                btn1.BackColor = Ob.Exit_Back;     // ** Use AppColors Background
                btn1.ForeColor = Ob.Exit_Fore;     // ** Use AppColors Foreground
                btn1.MouseHover += ButtonHover;    // ** Call Action on Mouse Hover
                btn1.MouseLeave += ButtonHoverEnd; // ** Call Action on Mouse Leave            
                btn1.Click += Btn1_Click;          // ** Call Click Action. ## Note += to handler function ##
                frm.Controls.Add(btn1);            // ** ADD BUTTON

                // ### Make New Button Set Details and Add to Form ###
                System.Windows.Forms.Button btn2 = new System.Windows.Forms.Button();
                btn2.Text = "Show Message Box";
                btn2.Left = 100;
                btn2.Top = 200;
                btn2.Width = 150;
                btn2.Height = 50;
                btn2.Click +=  (sender,btn2Args) => // ** Optional Click Method
                                {
                                    System.Windows.Forms.MessageBox.Show("OK");
                                };
                frm.Controls.Add(btn2);              // ** ADD BUTTON



                // Change some Form Settings            
                frm.Text = "Window Title";
                frm.Width = 600;
                frm.Height = 600;
                // Show Form (use Dialog else closes immediately!)
                frm.ShowDialog();
            }

            private static void Btn1_Click(object sender, EventArgs e)
            {
                // ### Close Active Form of Application ###
                System.Windows.Forms.Form.ActiveForm.Close();
            }

            private static void ButtonHover(object sender, EventArgs e)
            {
                // ### Note brackets around object on RHS ###
                System.Windows.Forms.Control btn = (System.Windows.Forms.Control) sender;
                btn.BackColor = Color.Red;
            }

            private static void ButtonHoverEnd(object sender, EventArgs e ) 
            {

                AppColors Ob = new AppColors();

                System.Windows.Forms.Control btn = (System.Windows.Forms.Control) sender;
                if (btn.Text == "Exit")
                {
                    btn.BackColor = Ob.Exit_Back;
                    btn.ForeColor = Ob.Exit_Fore;
                }

            }

        }
    }




## Message Box

    System.Windows.Forms.MessageBox.Show("Hello");  

## Selenium Example

Start a new console project and run NuGet Install-Package Selenium.WebDriver -Version 3.12.0   
Load ChromeDriver For Relevent version of Chrome See details on ChromeDriver web page.  
Example opens BBC and Clicks list item for Weather... Nb Thread.Sleep

NB Run in comand line as  C:\...\dotnet projectname.dll  

    using System;  
    using OpenQA.Selenium;  
    using OpenQA.Selenium.Chrome;  

    namespace  SeleniumExample01
    {
        class Program
        {
            static void Main(string[] args)
            {
                Console.WriteLine("Selenium Example!");
                IWebDriver MyDriver = new ChromeDriver(@"C:\ChromeDriverWin32");
                MyDriver.Navigate().GoToUrl("http://www.bbc.co.uk");
                MyDriver.FindElements(By.ClassName("orb-nav-weather"))[0].Click();
                System.Threading.Thread.Sleep(3000);
                MyDriver.Quit();
            }
        }
    }

## CurlIsh


    using System;  
    using System.Net;  

    namespace CurlIsh  

      {  
       class Program  
         {  
            static void Main(string[] args)    {  
                /* Returns Initial Returned HTML NO JavaScript Is Run!!! */  
                WebClient NewWc = new WebClient();  
                String HTMLListing;  
                HTMLListing=NewWc.DownloadString(args[0]);  

                Console.Write(HTMLListing);  
                Console.WriteLine("Code For " + args[0] + "\nPress Return To Close");  
                Console.Read();  
            }  
         }  
      }  


## Text Box And Rich Text Box


                    // Make New Text Box; Set Details and Add to Form
                    System.Windows.Forms.TextBox TB = new System.Windows.Forms.TextBox();
                    TB.Top = 300;
                    TB.Left = 100;
                    TB.Height = 50;
                    TB.Width = 300;
                    frm.Controls.Add(TB);


                    // Make New Rich Text Box; Set Details and Add to Form
                    System.Windows.Forms.RichTextBox RTB = new System.Windows.Forms.RichTextBox();
                    RTB.Top = 400;
                    RTB.Left = 100;
                    RTB.Height = 300;
                    RTB.Width = 300;
                    frm.Controls.Add(RTB);

## Multiple Code Files

// File Initial.cs  
    using System;  
    using System.Collections.Generic;  
    using System.ComponentModel;  
    using System.Configuration;  
    using System.Data;  
    using System.Drawing;  
    using System.Linq;  
    using System.Text;  
    using System.Threading.Tasks;  
    using System.Windows.Forms;  

    namespace MyNameSpaceName  
    {
        public partial class Form1 : Form
        {
              \\...Statements etc
        }
    }  

// NewFile.cs  

    namespace MyNameSpaceName
    {
        public partial class Form1
        {
              \\...Statements etc
        }
    }


## Forms From Form Project Debug Help  

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Threading.Tasks;
    using System.Windows.Forms;

    namespace YourProjectName
    {
    	static class Program
    	{
		/// <summary>
		/// The main entry point for the application.
		/// </summary>
		[STAThread]
		static void Main()
		{
			Application.EnableVisualStyles();
			Application.SetCompatibleTextRenderingDefault(false);
                        //A form class has been created as Form 1 below is the standard Run method
			//Application.Run(new Form1());	

                        // Run this way so that the form can be viewed as local variable FF in debug....
			Form1 FF = new Form1();
			FF.ShowDialog();
		}
	}

    }
