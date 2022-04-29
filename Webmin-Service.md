# Webmin Service installation

1. Webmin Installation 
2. Access to Webmin
3. Webmin Modules

**1. Webmin installation**
To install webmin we will frist go to the website were the installer is hosted.

`https://prdownloads.sourceforge.net/webadmin/webmin_1.991_all.deb`

**1.1** Once downloaded we will get a .deb file, use the `dpkg -i` to install the package.

![imatge](https://user-images.githubusercontent.com/101892337/165144858-bbe50b4b-1e39-4a3a-b9e1-31ea8bea8d7f.png)

**1.2** When finished we now can use webmin!

![imatge](https://user-images.githubusercontent.com/101892337/165145194-cb1e0dcd-a2d0-4e7f-b7ae-d9eb4be14bd2.png)

**1.3** Just for the sake of it, we will change the port in the configuration file, so we will know it in the future when needed.

![imatge](https://user-images.githubusercontent.com/101892337/165145372-f66336bd-1955-4333-865c-5a10476deea1.png)

**1.4** We change the numbers from `port=10000` to `port=8000`.

![imatge](https://user-images.githubusercontent.com/101892337/165145688-0c32aa16-2862-402c-84d5-4575bac898ac.png)

**2** When we save the changes, we’ll have to restart our Webmin service for them to apply using: 

`/etc/init.d/webmin restart`

If we now try to access the address that was shown earlier in the installation, we’ll be greeted by the login screen.

**2.1** We shall now use a user with sudo permissions to access the application.

(In case you want to create a new one do the following:
sudo adduser (username)

And then:
sudo adduser (username) sudo)

![imatge](https://user-images.githubusercontent.com/101892337/165147337-9e34ce6d-bbc4-4fba-9090-e00218595779.png)

**3** Once we’re logged in, we’ll want to configure our Apache service to have more than one virtual host.
We are going to access the modules and select “Apache Webserver”

![imatge](https://user-images.githubusercontent.com/101892337/165147693-4dba6aa8-b456-4a29-9926-e8c05694c3dd.png)

**3.1** Now, select the option “Create virtual host”.
Now, we will specify the port (we’ll be using port 8001) and specify the document root. That’s where all of our files will be located (we created a new folder)


![imatge](https://user-images.githubusercontent.com/101892337/165148151-556506ff-7ff3-47b0-a1e9-521d2a5c860e.png)

**3.2** Now, we will specify the port (we’ll be using port 8001) and specify the document root. That’s where all of our files will be located (we created a new folder)


![imatge](https://user-images.githubusercontent.com/101892337/165148445-1052e44c-0d49-44a9-a3ff-09fc3cfcdf02.png)

**3.3** Make sure that the following options are set like ours in case you don’t know what you’re doing.

![imatge](https://user-images.githubusercontent.com/101892337/165148717-b5d90aea-acf4-47f3-86c0-ac44dac81e97.png)

[**After this we will install MySQL module**](https://github.com/Alisu-official/Linux-Server/wiki/MySQL-Service-Install-using-Webmin)
