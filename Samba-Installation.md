# Samba Installation

***
### 1. Installing Samba

### 2. Configure Samba
***
**1.1** Installing samba using `apt-get install samba samba-common python-glade2 system-config-samba`

![imatge](https://user-images.githubusercontent.com/101892337/167191871-fe8b3834-2881-4a23-ac9b-43b443430444.png)

**2.1** Now that we have installed Samba, we’ll create a directory in our home folder that we’ll use to share our files.

![imatge](https://user-images.githubusercontent.com/101892337/167192296-f768425b-b977-4113-a71f-63ad82fd5c07.png)

**2.2** Now, we’ll edit the following configuration file:

![imatge](https://user-images.githubusercontent.com/101892337/167192371-3c68e0d8-52c4-4170-bfba-df6d1fe5550f.png)

**2.3** And we’ll add our entry. We can put a random comment. We’ll need to specify what directory we’ll use to share our files (the one created before).

![imatge](https://user-images.githubusercontent.com/101892337/167192515-3aa383a6-850c-4f51-aceb-3bd94c79aa91.png)

**2.4** Now, we’ll restart our service and add an exception to our firewall so connections through Samba can be made.

![imatge](https://user-images.githubusercontent.com/101892337/167192701-905736a7-fbf0-44ec-a4e1-6d9ceaa9e631.png) 

![imatge](https://user-images.githubusercontent.com/101892337/167192760-808cea87-d245-4c48-9b6e-6193db0488f0.png)

**2.5** Connecting to the smb service

![imatge](https://user-images.githubusercontent.com/101892337/167192923-ecd471ee-7c38-42d9-a32e-299d679789fa.png)

![imatge](https://user-images.githubusercontent.com/101892337/167192980-c4839a0c-9a62-4e4a-a04a-e573067889a0.png)

**2.6** Making a new folder to an specific user with specific permissions

![imatge](https://user-images.githubusercontent.com/101892337/167195003-e3be0aaf-4b9c-4cd7-a7b7-c421ee94406f.png)

**2.7** We’ll now create as many folders and users as we need. We’ll create 3.

![imatge](https://user-images.githubusercontent.com/101892337/167195127-dfed1ea5-233b-40f9-b9a9-9bde5508d79c.png)

**2.8** We’ll assign permissions and modify our configuration file as needed. Here’s an example of ours:

![imatge](https://user-images.githubusercontent.com/101892337/167195223-16c72185-f999-4cb8-bf8a-177853a3da21.png)

Depending on the permissions we assign to our directories, most of this configuration CAN be skipped, but it’s always a good idea to make sure things will in fact go as planned, so just to make sure, experiment with these settings and try to make it as fail proof as possible.




