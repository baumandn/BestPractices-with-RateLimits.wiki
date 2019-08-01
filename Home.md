The Vault API is a powerful tool which can allow you to write scripts and programs to interact and integrate with Veeva Vault. It is important to keep in mind when working with the API that Vault limits the number of API calls that can be made every 5 minutes (burst limit) and every 24 hours (daily limit). You can read more about the Vault API in our [Help Documentation](http://vaulthelp.vod309.com/wordpress/troubleshooting/about-vault-api/#about_api_transaction_limits) and [Developer Documentation](https://developer.veevavault.com/docs/#rest-api).

***

## Introduction
This project covers some best practices when developing in order to keep your API requests to a minimum. We will cover: 
* Avoiding unnecessary authentication calls.
* Monitoring and regulating API request rates

***
## Setup
This project runs in your local IDE and connects to a Vault based on your entered user and environment information. This uses JDK 8, as well as the JSON-simple, and GSON external libraries. You can download these libraries from GitHub or simply download the JAR files with the below links. Please note that this cannot be used in Vault environments prior to v19.2, as it references HTTP headers which were introduced with this release. 
 
* [JSON-simple GitHub](https://github.com/fangyidong/json-simple) 
* [JSON-Simple JAR](http://www.java2s.com/Code/Jar/j/Downloadjsonsimple111jar.htm) 

* [GSON GitHub](https://github.com/google/gson)
* [GSON JAR](http://www.java2s.com/Code/Jar/g/Downloadgson222jar.htm). 


***
### Import Steps

1. Clone or Download the sample project from GitHub
2. Unzip the file in your desired location
   * If using **Eclipse**, select File -> Import -> Projects from Folder or Archive, Press the **Directory** button and navigate to the **BestPractices-with-RateLimits-master** folder, and press **Finish**
   * If using **IntelliJ**, select **Import Project** navigate into the **BestPractices-with-RateLimits-master** and select the **.Project** file, click through **Next** and then **Finish**
3. Open the `httpConnector` class
4. Enter your Vault environment URL as a String on line 28, replacing the text and brackets

```
	//Enter your environment URL
	private String environment =  "{enter your Vault URL}";
```
5. Enter your Vault username and password as Strings on lines 44 and 45 respectively, replacing the text and brackets

```
		//Enter user information
		String user = "{enter your Vault username}";
		String pass = "{enter your Vault password}";
```

The main method for this project is held in `com.bauman.bestPractices.rateLimitBestPractices`, which class calls methods in `com.bauman.httpComms.httpConnector` in order to connect to Vault using the API.