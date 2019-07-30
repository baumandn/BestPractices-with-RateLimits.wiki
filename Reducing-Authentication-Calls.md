## Keeping your Session Active
An Authentication Token generated for a Vault environment using an authentication call remains valid as long as it is being used. When your Vault environment has a Session Duration of 20 minutes, then the token will expire after 20 minutes have passed without it being used. By making an authentication call once and storing the Authentication Token you can reuse this without the need for additional authentication for subsequent calls. In an instance where you are not sure how long a local process will take to complete but want to keep the same session active, you can set a timer to make a call near your expiration in order to keep the current token active.

### Key Concepts
* Storing your Authentication Token for future use
* Keeping your Authentication Token active to reduce authentication calls

## Active Authentication Logic
When our `httpConnector` class is first created we declare some Private String variables in order to hold the authentication token as well as the environment URL for our subsequent API calls. The `vaultAuthGen` method is always the first thing called when launching our program in order to generate and store our authentication token in these class declared variables.

```