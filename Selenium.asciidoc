Questions:
* Implicit-Explicit-Fluent
* Refresh page:  
                driver.navigate().refresh()
* WebDriver hub:
                String URL = "http://www.DemoQA.com";
 		String Node = "http://192.168.1.164:4444/wd/hub";
 		DesiredCapabilities cap = DesiredCapabilities.firefox(); 
 		driver = new RemoteWebDriver(new URL(Node), cap);