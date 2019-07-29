## API Rate Limit Headers
Vault API responses include HTTP header data containing the current remaining number of calls for the 5-minute burst window, 24-hour daily window, as well the total limits for these windows. The Burst and Daily Limits in your different Vault environments may vary, and so by pulling this information from the returned headers, we can find the percentage of calls left for a given timeframe and dynamically adjust our request rate as needed. 

### Key Concepts
* Pull HTTP `X-VaultAPI-BurstLimitRemaining`, `X-VaultAPI-DailyLimitRemaining`, `X-VaultAPI-BurstLimit`, and `X-VaultAPI-DailyLimit` from API response.
* Compare Burst Limit and Daily Limit headers to find the percentage of each limit currently used for every response.
* Set a 1/4-second delay when 75% of Burst limit or 50% of Daily limit remains.
* Set a 1-second delay when 50% of Burst limit or 25% of Daily limit remains.

## Method Logic
The `checkAPILimits` method is called at the end of any API request the program makes to Vault and is passed the `HttpURLConnection` data type from the API call made as the `connector` variable. It then pulls the required header information, storing them as doubles, and calculates the current percentage remaining with the below code.

```		
                //Get headers from call response and store as doubles
		double dailyCount = Integer.parseInt(connector.getHeaderField("X-VaultAPI-DailyLimitRemaining"));
		double burstCount = Integer.parseInt(connector.getHeaderField("X-VaultAPI-BurstLimitRemaining"));
		double dailyLimit = Integer.parseInt(connector.getHeaderField("X-VaultAPI-DailyLimit"));
		double burstLimit = Integer.parseInt(connector.getHeaderField("X-VaultAPI-BurstLimit"));
		
		//Write remaining limit as percentage reached
		double dailyPercentRemaining = (dailyCount * 100) / dailyLimit;
		double burstPrecentRemaining = (burstCount * 100) / burstLimit;
```

Once the remaining percentages have been calculated, a decision can be made to delay your processes when the desired percentage is remaining. The below code delays our process from continuing for 1 second if less than 50% of the Burst Limit or 25% of the Daily limit is remaining, and then checks if less than 75% of the Burst Limit or 50% of the Daily Limit is remaining and if so delays our process for 1/4 of a second. When there is more of both limits remaining then there is no delay implemented.

```
	    //Set sleep delay timer depending on percentage of API limits remaining
	    if (burstPrecentRemaining < 50  || dailyPercentRemaining < 25) {
	    	
	    	//delay 1 second
		System.out.println("Delaying 1 second");
	    	Thread.sleep(1000);
	
	    }
	    else if (burstPrecentRemaining < 75 || dailyPercentRemaining < 50) {
	    	
	    	//Delay 1/4 of a second
	    	System.out.println("Delaying 1/4 second");    
	    	Thread.sleep(250);
	    	
	    }
	    else {
	    	
	    	System.out.println("No delay");    
	
	    }
```

Throttling your process like this when making multiple back to back API calls can ensure that you never reach your limits and others are free to connect to your Vaults API during the same timeframe. This is demonstrated by our main class looping through making an API call 2000 times and shows our method dynamically slowing down this process based on the limit information in the header of each call.

```
		//Monitoring and Regulating API Request Rates demonstration 
		for (int i=0; i<2000; i++) {
			
			callMaker.getVersions();
		System.out.println("Loop #" + (i+1) +"\n");
		
		}
```