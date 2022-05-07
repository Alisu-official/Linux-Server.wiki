# FTPS installation

***
### 1. Installing FTPS

### 2. Configure FTPS
***
**1.1** Installing the vsftpd package with `apt install vsftpd`

![imatge](https://user-images.githubusercontent.com/101892337/166291831-afb56ea7-6da2-456e-94fd-dfa784323eae.png)

**1.2** Start and enable the service.

![imagen](https://user-images.githubusercontent.com/101892337/167264368-68ad13c5-16a9-4ef7-9f43-04922ab34e88.png)

**1.3** We now copy the configuration file in case we mess something up. That way, we can restore to the default configuration.

![imagen](https://user-images.githubusercontent.com/101892337/167264376-bc184e6d-b03f-4607-b18a-aac7f29c5a0b.png)

**2.1** Make a new user

![imagen](https://user-images.githubusercontent.com/101892337/167264393-8604c4ca-f6ec-4adf-bc5f-c1c3322bd7c7.png)

![imagen](https://user-images.githubusercontent.com/101892337/167264397-cc1038ea-882a-4c61-a8ff-efe2d1487b17.png)

**2.2** Now, we’ll enable SSL and change the port that the service normally uses.

![imagen](https://user-images.githubusercontent.com/101892337/167264408-cf2ac3d4-0e31-4b70-9a8e-611aec18fcca.png)

**2.3** Now, if we want to allow anonymous access and create a specific directory for that user, we’ll change “anonymous_enable=NO” for “anonymous_enable=YES”, then we’ll specify the root of our anonymous folder, in this case, /var/ftp/anon.

![imagen](https://user-images.githubusercontent.com/101892337/167264416-bea005b1-cae4-405a-a17c-19be661bb94a.png)

**2.4** Once that’s done, we’ll be able to log in onto our FTP service using different users we created that have their own FTP folder or use our anonymous user and access a read only folder (the one specified before).

![imagen](https://user-images.githubusercontent.com/101892337/167264430-56821622-5e09-4bc0-8e68-94947f35b2e9.png)

**2.5** And as we said, if we connect using a user from our system, they’ll have their own folders with write permission by default.

![imagen](https://user-images.githubusercontent.com/101892337/167264443-ae5ef32a-b465-4109-9b80-c46b43a95914.png)

