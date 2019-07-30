The Vault API is a powerful tool which can allow you to write scripts and programs to interact and integrate with Veeva Vault. It is important to keep in mind when working with the API that Vault limits the number of API calls that can be made every 5 minutes (burst limit) and every 24 hours (daily limit). You can read more about the Vault API in our [Help Documentation](http://vaulthelp.vod309.com/wordpress/troubleshooting/about-vault-api/#about_api_transaction_limits) and [Developer Documentation](https://developer.veevavault.com/docs/#rest-api).

***

## Introduction
This project covers some best practices when developing in order to keep your API requests to a minimum. We will cover: 
* Avoiding unnecessary authentication calls.
* Monitoring and regulating API request rates

***
## Setup
This project runs in your local IDE and connects to a Vault based on your entered user and environment information. Please note that this cannot be used in Vault environments prior to v19.2, as it references HTTP headers which were introduced with this release. 

1. Clone or Download the sample project from GitHub.
2. Open your IDE and import this ZIP file as a new project
3. Open the `httpConnector.java` class
4. Enter your Vault environment URL as a String on line 35, replacing the text and brackets

```
	//Enter your environment URL
	private String environment =  "{enter your Vault URL}";
```
5. Enter your Vault username and password as Strings on lines 51 and 52 respectively, replacing the text and brackets

```
		//Enter user information
		String user = "{enter your Vault username}";
		String pass = "{enter your Vault password}";
```

This project uses `com.bauman.bestPractices.rateLimitBestPractices` to house the main method, which class calls the methods in `com.bauman.httpComms.httpConnector` in order to connect to Vault using the API.