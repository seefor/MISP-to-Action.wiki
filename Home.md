1.  Fetch MISP Default JSON [payload](https://raw.githubusercontent.com/MISP/MISP/refs/heads/2.4/app/files/feed-metadata/defaults.json) 
2. Explode MISP Default - for each item in the the array from the above then we will Fetch each URL from the Feed ( Now some feeds will error out so we will enable "Emit failure event") 
3.  **MISP Feed Contains IOCs** - Then we will check if the IOC is in the each feed
4.  Enter a name for your key or token.
5. **Get feed name** - Now we capture each feed name
6. **Implode MISP Defaults** - Implode brings it all the items back together