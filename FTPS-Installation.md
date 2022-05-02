# FTPS installation
WIP
***
### 1. Installing FTPS

### 2. Configure FTPS
***
**1.1** Installing the vsftpd package with `apt install vsftpd`

![imatge](https://user-images.githubusercontent.com/101892337/166291831-afb56ea7-6da2-456e-94fd-dfa784323eae.png)

**1.2** Start and enable the service.

![imatge](https://user-images.githubusercontent.com/101892337/166293124-4738fe32-2ddb-4936-b13d-701a36a70be9.png)

**1.3** We now copy the configuration file in case we mess something up. That way, we can restore to the default configuration.

![imatge](https://user-images.githubusercontent.com/101892337/166293260-46b9d507-302e-470f-9d1a-8edf65f2f847.png)

**1.4** Adding a new user for the service.

![imatge](https://user-images.githubusercontent.com/101892337/166293394-ed76fdaf-52e8-4aba-bfaa-67ee868a06c2.png)

![imatge](https://user-images.githubusercontent.com/101892337/166293429-97fd1407-3079-41be-b65b-db3300acb6d3.png)

**2.1** We activate the SSL, we can also change the port here.

![imatge](https://user-images.githubusercontent.com/101892337/166293698-de4ca38e-95aa-4344-8051-ae136b916177.png)

**2.2** For testing purposes we enable the anonymous login.

![imatge](https://user-images.githubusercontent.com/101892337/166293915-e98e0b02-cd5b-48df-86c5-cd9fff39da28.png)
