# Apache installation

***
### 1. Installing Apache

### 2. Configure Virtual Hosts
***

**1.1** To installing the Apache service we need to go to the terminal and type `sudo apt-get install apache2`

![imatge](https://user-images.githubusercontent.com/101892337/166000445-5e61e883-e2bb-4184-adaf-0302461886f4.png)

**1.2** To verify Apache was installed correctly, open a web browser and type: `http://localhost`

![imatge](https://user-images.githubusercontent.com/101892337/166000347-60450f22-5bbd-41b3-a19c-6f4d93a80c5a.png)

**2.1** This can be optional but we will change the port we will be using. Use `nano /etc/apache2/ports.conf` to locate the folder.

Inside the folder we can add/change the line that says `Listen 80`

![imatge](https://user-images.githubusercontent.com/101892337/166001154-3697398a-10e0-4453-9e05-e3d2fdaf4f83.png)

Once that is done the service will listen to those ports.


**2.2** We’re now going to create a new virtual host inside our apache folder. we will access `/etc/apache2/sites-available` and create a new file named (domainname).conf

Now, we insert the following information as an example, but edit it as you need to. Remember to change the document root to match your apache content folder

![imatge](https://user-images.githubusercontent.com/101892337/166000683-5df6d54e-7ea4-4891-8b67-43daa8468574.png)

![imatge](https://user-images.githubusercontent.com/101892337/166000718-a1c5b4a9-a8ed-41e6-89bd-a69c62c5ea87.png)

![imatge](https://user-images.githubusercontent.com/101892337/166000748-4c6905f7-da8f-402d-9e55-cb0c8b38ff6d.png)

**2.3** Now we do `systemctl restart apache2` and now if we try to access localhost:(port specified) we’ll see the content of the page in question.

