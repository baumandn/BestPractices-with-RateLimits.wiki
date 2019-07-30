## Keeping your Session Active
An Authentication Token generated for a Vault environment using an authentication call remains valid as long as it is being used. When your Vault environment has a Session Duration of 20 minutes, then the token will expire after 20 minutes have passed without it being used. By making an authentication call once and storing the Authentication Token you can reuse this without the need for additional authentication for subsequent calls. In an instance where you are not sure how long a local process will take to complete but want to keep the same session active, you can set a timer to make a call near your expiration in order to keep the current token active.

### Key Concepts
* Storing your Authentication Token for future use
* Keeping your Authentication Token active to reduce authentication calls

## Active Authentication Logic
When our `httpConnector` class is first created we declare some Private String variables in order to hold the authentication token as well as the environment URL for our subsequent API calls. 

```
	private String auth;
	private String versionURL;
	private String environment =  "{enter your Vault URL}";
```

Using your entered user and environment information the `vaultAuthGen` method builds the authentication URL and when it received a successful response writes the returned authentication string as our `auth` value.

```
		//Enter user and environment information
		String user = "{enter your Vault username}";
		String pass = "{enter your Vault password}";
		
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
```

Now `auth` can be used for all subsequent API calls, as seen in our `getVersions` method.

```
		//Set request headers
		con.setRequestProperty("Authorization", auth);
```