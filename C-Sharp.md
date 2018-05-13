## C Sharp(#c-sharp)
### Selenium Example(#selenium-example)

### Selenium Example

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
