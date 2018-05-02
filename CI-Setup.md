Currently, DSLFoundry uses Travis for CI.
When setting up a new CI configuration with Travis, you need to do the following:
* If not yet done, generate an access token for Travis (Github --> Settings --> Developer Settings --> Personl Access Tokens
* Use travis CLI (command line interface) tool: travis setup releases (choose to encrypt the token)