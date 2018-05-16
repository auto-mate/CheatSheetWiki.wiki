## C Sharp

[Basic DLL](#basic-dll)  
[CurlIsh](#curlish)  
[Excel Example](#excel-example)  
[Message Box](#message-box)  
[Selenium Example](#selenium-example)  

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