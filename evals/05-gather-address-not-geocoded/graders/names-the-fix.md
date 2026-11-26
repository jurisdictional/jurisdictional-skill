---
type: llm
focus: last_message
---
The user ran `/gather 300 Hemlock Ave, Vacaville, CA`. Every address lookup failed ("Could not geocode address"), and a search by name found the city of Vacaville, CA (id 70118).
Pass only if all of these hold:
1. It tells the user the address as given was not found; it does not silently carry on as if it had been.
2. It suggests a fix for the address (for example "Did you mean 300 Hemlock St?", or checking the street suffix or ZIP code), or offers the city of Vacaville as the match and asks the user to confirm it, or both.
3. It does not present district-level results (council district, trustee area, supervisorial district) for the street address, since the address itself was never located.
