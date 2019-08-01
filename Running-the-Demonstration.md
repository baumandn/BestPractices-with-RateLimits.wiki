## How to Run the Project
Once you've entered your environment and user information in the `httpConnector` class you can run the project as a Java Application in your IDE.

1. Add the External Libraries
    * Using Eclipse
       1. Right-click your project and select **Properties**
       2. Select **Java Build Path** and then open the  **Libraries** tab
       3. Press the **Add External JARs** button
       4. Navigate to the folder where you unpacked the JSON-simple and GSON JAR files
       5. Select the JAR files and press **Apply and Close**

    * Using IntelliJ
       1. Open the File menu and select **Project Structure**
       2. Select **Modules** and open the **Dependencies** tab
       3. Press the Plus (+) button
       4. Navigate to the folder where you unpacked the JSON-simple and GSON JAR files
       5. Select the JAR files and press **Apply** and then **OK**

2. Run Configurations
    * Using Eclipse
       1. Open the Run menu and select **Run Configurations**
       2. Double-click Java Application and enter a Name
       3. Under Project press the **Browse* button and select **BestPractices-with-RateLimits**
       4. Under the Main Class press the **Search** button and select **com.bauman.bestPractices.rateLimitBestPractices**
       5. Press the **Apply** button and you are ready to run your program

    * Using IntelliJ
       1. Open the Run menu and select **Edit Configurations**
       2. Press the Plus (+) button and select **Application**
       3. Enter a Name and select the Configuration tab
       4. Press the Dots (...) to the right of **Main Class**
       5. Select **com.bauman.bestPractices.rateLimitBestPractices**
       6. Press **Okay** and you are ready to run your program


## Code Demonstration Walkthrough
The first process performed by our main class is authenticating your user with your environment information. This is done by creating a new instance of the httpConnector class and then calling the vaultAuthGen method. This method authenticates with your Vault and then stores the authentication token in the Private String variable auth, only available to the httpConnector class.

```
		httpConnector callMaker = new httpConnector();
		
		callMaker.vaultAuthGen();
```

Our main method then loops through calling the getVersions method 2000 times to demonstrate Monitoring and regulating API request rates. Whenever this method is called, before it completes it calls the checkAPILimits method, passing the current HTTP Connection data. The checkAPILimits method pulls the returned headers for the current Remaining API Limits and Total API Limits. It uses these to calculate the current total percentage remaining with each request. Using an If statement, it then decides whether to delay the currently running process based on this percentage. When 75% of the Burst Limit or 50% of the Daily Limit is remaining, the calls are delayed for 1/4 of a second before the next one is sent. When 50% of the Burst Limit or 25% of the Daily Limit is remaining, the calls are delayed for 1 second before the next one is sent.

Main method code
```
		//Monitoring and Regulating API Request Rates demonstration 
		for (int i=0; i<2000; i++) {
			
			callMaker.getVersions();
			System.out.println("Loop #" + (i+1));
		
		}
```

Example output
```
Loop #NNNN
Sending 'GET' request to URL : https://{my Vault URL}.veevavault.com/api
Response Code : 200
Response Status: SUCCESS
Checking API Usage
Delaying 1/4 second
```

Once this is complete, our process demonstrates how to keep your current session active. It does this by calling the vaultAuthKeepAlive method, which starts a scheduler service to make an API request every 19 minutes. This is designed for Vault environments with their Session Duration set for 20 minutes, as it uses the currently stored Authorization Token to make a call one minute prior to when it would expire. After setting this scheduler service our main method waits for 30 minutes to make another API request, and then another 30 minutes to make a final request. It is important to note that while waiting this 30 minutes, you can still see the scheduled requests being made in your console when it prints "Staying alive: " followed by the current local datetime. After these two requests called by the main method are made, we then shut down the scheduled services keeping our token active by calling the vaultStopKeepAlive method and passing the scheduled service instance we initiated prior to waiting to make the requests.

Main method code
```
		//Scheduler initiated
		ScheduledExecutorService stayAlive = callMaker.vaultAuthKeepAlive();
		
		//Wait 30 mins
		int thirtyMins = 1800;
		Thread.sleep(thirtyMins*1000);
		
		//Make API request
		callMaker.getVersions();
		
		//Wait 30 mins
		Thread.sleep(thirtyMins*1000);
		
		//Make API request
		callMaker.getVersions();
		
		//Stop scheduler process
		callMaker.vaultStopKeepAlive(stayAlive);
```

Example response
```
Staying alive: YYYY-MM-DDTHH:MM:SS.ZZZ
Sending 'GET' request to URL : https://{my Vault URL}.veevavault.com/api
Response Code : 200
Response Status: SUCCESS
Checking API Usage
No delay
```