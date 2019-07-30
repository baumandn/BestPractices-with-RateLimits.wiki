## Keeping your Session Active
A Session ID token generated for a Vault environment using an authentication call remains valid as long as it is being used. When your Vault environment has a Session Duration of 20 minutes, then the token will expire after 20 minutes have passed without it being used. By making an authentication call once and storing the Session ID token you can reuse this without the need for additional authentication for subsequent calls. In an instance where you are not sure how long a local process will take to complete but want to keep the same session active, you can set a timer to make a call near your expiration in order to keep the current token active.

### Key Concepts
* Storing your authentication token for future use
* Keeping your authentication token active to reduce authentication calls

## Active Authentication Logic
