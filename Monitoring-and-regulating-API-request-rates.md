## API Rate Limit Headers
Vault API responses include HTTP header data containing the current remaining number of calls for the 5-minute burst window, 24-hour daily window, as well the total limits for these windows. The Burst and Daily Limits in your different Vault environments may vary, and so by pulling this information from the returned headers, we can find the percentage of calls left for a given timeframe and dynamically adjust our request rate as needed. 

### Key Concepts
* Pull HTTP `X-VaultAPI-BurstLimitRemaining`, `X-VaultAPI-DailyLimitRemaining`, `X-VaultAPI-BurstLimit`, and `X-VaultAPI-DailyLimit` from API response.
* Compare Burst Limit and Daily Limit headers to find the percentage of each limit currently used for every response.
* Set a 1/4-second delay when 75% of Burst limit or 50% of Daily limit remains.
* Set a 1-second delay when 50% of Burst limit or 25% of Daily limit remains.

## Method Logic
