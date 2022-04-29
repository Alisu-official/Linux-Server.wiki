# PHPmyadmin installation

***

### 1. Installing PHPmyadmin
 
### 2. Configure PHPmyadmin

***

**1.1** At first we will go to our terminal with sudo and type this command.

`sudo apt-get install -y phpmyadmin php-mbstring`

![imatge](https://user-images.githubusercontent.com/101892337/165996651-d4d112b2-42db-410a-84fe-3a687cb3fac8.png)

![imatge](https://user-images.githubusercontent.com/101892337/165996734-59e0bdce-9149-4e70-ad82-9decf69775e9.png)

**1.2** After this, the installer asks to input a password. The program creates a default user named "phpMyAdmin" and the password you type here works as an administrator password for this user.

![imatge](https://user-images.githubusercontent.com/101892337/165997039-93b997df-0db6-4d70-91a4-f5eb66c7f47c.png)

**2.1** Through Mysql we will grant permissions to modify our database.

![imatge](https://user-images.githubusercontent.com/101892337/165997316-9bf0d5b9-2001-4506-bca9-586f257d162e.png)

![imatge](https://user-images.githubusercontent.com/101892337/165997374-30e1bfeb-00e0-4721-8891-7b9babbd4dec.png)

**2.2** Now we’ll create a new user to manage our database

![imatge](https://user-images.githubusercontent.com/101892337/165997442-cab5e105-063a-4ad2-a77c-64a11d6e5af3.png)

**2.3** And now if we access http://localhost/phpmyadmin and login as our new user we’ll be able to see our databases

![imatge](https://user-images.githubusercontent.com/101892337/165997593-f60f8b06-d443-4d8c-8ab9-6e9ddc522801.png)

**2.4** To change our phpMyAdmin port, we’ll have to edit `/etc/phpmyadmin/config.inc.php`

and add the following line: `$cfg['Servers'][$i]['port'] = '8002';`

![imatge](https://user-images.githubusercontent.com/101892337/165998204-b3e0480d-19d9-426b-aadc-666f490bbb06.png)

**2.5** Finally, when we access phpMyAdmin, we’ll see that the changes have already been applied and can now access through our new port!

![imatge](https://user-images.githubusercontent.com/101892337/165998318-e9b78a98-2732-44b9-8998-98f96dd09c08.png)

