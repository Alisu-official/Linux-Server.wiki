# MySQL Database Server Service installation using Webmin

### 1. Install MySQL service in Webmin
 
### 2. Configure MySQL


***


**1.1** Select the MySQL Database Server module

![imatge](https://user-images.githubusercontent.com/101892337/165987780-db2e0776-eaf4-47a5-a6a1-edb421e3dab7.png)

![imatge](https://user-images.githubusercontent.com/101892337/165988125-522ed380-be1b-4579-b027-b7df096c132d.png)

**1.2** A list of different dependencies that’ll be installed will now appear. Hit install now.

![imatge](https://user-images.githubusercontent.com/101892337/165988265-9630672d-a6be-4dc2-ba47-31a5c128946e.png)

**1.3** Once installed, we can return to the MySQL module.

![imatge](https://user-images.githubusercontent.com/101892337/165988350-19bb2806-d276-4a2f-bd55-754848e5714d.png)

**2.1** Now to configure MySQL we will go to the config file.

![imatge](https://user-images.githubusercontent.com/101892337/165988616-2573f66e-32f1-463a-a694-faa8fdb0388e.png)

**2.2** If you want to change the port, you can go into the Edit Config Files option.

![imatge](https://user-images.githubusercontent.com/101892337/165988651-7165b71c-8d37-4fa9-a1f8-f5a5ac427949.png)

**2.3** Now select the following option, uncomment the line and then change the port to your desired one

![imatge](https://user-images.githubusercontent.com/101892337/165988860-b93e81f5-fd96-46a8-8e4c-7096b25393c4.png)

Now, restart the service

`sudo /etc/init.d/mysql restart`

After the restart we will have MySQL service installed by webmin.