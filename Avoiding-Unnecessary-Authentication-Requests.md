## Keeping your Session Active
An Authentication Token generated for a Vault environment using an authentication request remains valid as long as it is being used. When your Vault environment has a Session Duration of 20 minutes, then the token will expire after 20 minutes have passed without it being used. By making an authentication request once and storing the Authentication Token you can reuse this without the need for additional authentication for subsequent requests. In an instance where you are not sure how long a local process will take to complete but want to keep the same session active, you can set a timer to make a request near your expiration in order to keep the current token active.

### Key Concepts
* Storing your Authentication Token for future use
* Keeping your Authentication Token active to avoid unnecessary authentication requests

## Active Authentication Logic
When our `httpConnector` class is first created we declare some Private String variables in order to hold the authentication token as well as the environment URL for our subsequent API requests. 

```
	//Enter your environment URL
	private String environment =  "{enter your Vault URL}";
	
	//Initiate Strings for storing authentication token and API version URL
	private String auth;
	private String versionURL;
```

Using your entered user and environment information the `vaultAuthGen` method builds the authentication URL and when it received a successful response writes the returned authentication string as our `auth` value.

```
		//Enter user information
		String user = "{enter your Vault username}";
		String pass = "{enter your Vault password}";
		
		System.out.println("Starting Authentication");
		
		//Set full call URL for authentication
		String callUrl = environment + "/api/v19.2/auth";
		URL obj = new URL(callUrl);
		HttpsURLConnection con = (HttpsURLConnection) obj.openConnection();

		//Set request method
		con.setRequestMethod("POST");
		
		//Write username and pass to authentication URL
		String urlParameters = "username=" + user + "&password=" + pass;
		
...
			//Check response status for success or failure
			JSONParser myJson = new JSONParser();
			JSONObject responseJson = (JSONObject) myJson.parse(response.toString());
			String responseStatus = (String) responseJson.get("responseStatus");
			System.out.println("Response Status: " + responseStatus);
			
			//Print failure string or store authentication token
			if (responseStatus.equalsIgnoreCase("success")) {
			
				auth = (String) responseJson.get("sessionId");
				System.out.println("Authentication Successful");
				
			}
...
```

Now `auth` can be used for all subsequent API requests, as seen in our `getVersions` method.

```
		//Set request headers
		con.setRequestProperty("Authorization", auth);
```

Often times once a request has been made to collect data from Vault some time will pass while this information is processed or compared to an external source, and then another API request needs to be made to Vault again as a result. In this case, your session may have expired based on your Vault environment's Session Duration setting. We can set our program to schedule making API requests to Vault using the same Authentication Token in order to keep this session active instead of having to make a new authentication request. This can be useful for tracking purposes as well, as you can make sure to have the same Session ID value in your Vault API Usage Logs for a single process. In our `vaultAuthKeepAlive` method we create a timed process that requests the `getVersions` method every 19 minutes using the currently stored Authentication Token.\

```
	public ScheduledExecutorService vaultAuthKeepAlive() throws Exception {
		
		System.out.println("keep alive started");
		Runnable keepAlive = new Runnable() {
			public void run() {
				try {
					System.out.println("Staying alive: " + LocalDateTime.now());
					getVersions();
				} catch (Exception e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
			}
		};
		
		ScheduledExecutorService exec = Executors.newScheduledThreadPool(1);
		exec.scheduleAtFixedRate(keepAlive , 0, 19, TimeUnit.MINUTES);
		return exec;

	}
```

We then store this scheduled service data in our `main` method while performing our other desired processes, and pass it to the `vaultStopKeepAlive` method in order to stop the process once we don't need to keep it valid any longer.

```
		ScheduledExecutorService stayAlive = callMaker.vaultAuthKeepAlive();
...
{Perform your desired processes here while token stays valid}
...
		callMaker.vaultStopKeepAlive(stayAlive);
```

Ending our timed process.
```
	public void vaultStopKeepAlive(ScheduledExecutorService exec) throws Exception {
		
		System.out.println("keep alive stopped");	
		exec.shutdown();

	}
```