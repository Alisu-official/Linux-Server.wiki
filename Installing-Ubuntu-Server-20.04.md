To obtain an .iso file of Ubuntu Server 20.04 we first have to go to the official ubuntu website.

_https://ubuntu.com/download/server_

![imatge](https://user-images.githubusercontent.com/101892337/165135323-bc0f0a8a-05e3-4b52-9d6a-061a7289a58c.png)

***

1-To start the installation process, place the bootable CD/DVD or USB in a port on your computer. Then boot from it by pressing your computer’s boot key F9, F10, F11, or F12 depending on the manufacturer settings.


2-When the system boots you will get the installer welcome interface shown in the following screenshot will ask you to select the installation language of your choice. Press Enter to continue. Then, select your keyboard layout and press Enter to proceed.

![imatge](https://user-images.githubusercontent.com/101892337/165137479-3a6d171c-f6ce-4ecf-96e5-eb3ae311efbb.png)

3. You can configure the IP address here. If your system is connected to a network, it should receive an IP address from your DHCP server. Press Done to continue.

![imatge](https://user-images.githubusercontent.com/101892337/165137902-13b51516-2fd5-46bc-a9c1-9444341ecdca.png)

4.You'll need to configure the Ubuntu archive mirror. The installer will select it automatically based on your country. Press Done to proceed.

![imatge](https://user-images.githubusercontent.com/101892337/165138346-920cb593-46e0-418e-87cb-eb2c1cc1f3b7.png)

5.The installer will create the root partition, then you can manually edit its sizes and also create a swap partition. For this machine we used the default settings.

![imatge](https://user-images.githubusercontent.com/101892337/165138631-e6a929f2-d9f3-49f5-887a-df42d00435a6.png)

6.Now create a user profile, you can put any name, server’s name, username, and a secure and strong password. Scroll to Done and press Enter. After this it will tell use to install the openSSH package for remote access, once that press done and enter.

![imatge](https://user-images.githubusercontent.com/101892337/165139312-56821077-1ad5-4a8d-90fe-2d01a80b15bd.png)

7.Here it will tell us that we can install snaps with spacebar, we will not need them for now.

![imatge](https://user-images.githubusercontent.com/101892337/165139340-79eb8cdd-8c30-4b86-9963-f98cc05cedbd.png)

8.After that we will install the system, once done hit reboot.

![imatge](https://user-images.githubusercontent.com/101892337/165139477-9f5ab685-c5cc-4fd3-b16a-b3e28bdde438.png)

9.Once the system is booted we will see this screen. It's very recommended to make an `sudo apt-get update`

![imatge](https://user-images.githubusercontent.com/101892337/165139682-bdede29e-ac8f-4474-964d-a14163fdb2aa.png)

10.After updating the packages we will use the `sudo apt-get install ubuntu-desktop` to install the desktop

![imatge](https://user-images.githubusercontent.com/101892337/165140109-2b4260d5-0184-4b61-9efc-8a964a846633.png)



