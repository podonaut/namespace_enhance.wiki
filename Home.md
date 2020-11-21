This is a module for the podlove plugin used on wordpress.  podlove allows it functionality to be enhanced by a directory to a subfolder written in php.

To add this module it expected that the user is comfortable with adding directories and files to a subdirectory of your wordpress install.  

### **DO NOT DO AN AUTOMATIC UPDATE OF THE PODLOVE PLUGIN IF YOU HAVE THIS MODULE INSTALLED**

If you log in to the server hosting your wordpress, the whole website will sit under one directory

i.e. https://gurucomedy.com is localed @ /home/douglaskastle/gurucomedy.com on my server, this is where the wordpress install is.

Make sure that you have the podlove plugin installed and activated (if you are reading this there you probably do)

Go to this directory:
<your wordpress install>/wp-content/plugins/podlove-publisher/lib/modules

Download the release zip:

`wget https://github.com/podonaut/namespace_enhance/releases/download/v0.1/namespace_enhance.tar.gz`

`tar -zxvf namespace_enhance.tar.gz`

in the directory you should find a new directory namespace_enhance.

Going back to the admin section of your wordpress site. Click on the the modules submenu for podlove in the left hand side bar of the admin menu.

![Menu](https://github.com/podonaut/namespace_enhance/blob/main/images/ns00.png)

The modules page will look now have an extra option

![](https://github.com/podonaut/namespace_enhance/blob/main/images/ns01.png)

Click the radio button on the left and at the bottom of the page there is a big save button, click SAVE

Now the same module will have more options, and look like this:

![](https://github.com/podonaut/namespace_enhance/blob/main/images/ns02.png)

**Locked **just enables or disables the podcast:locked tag

**Funding **is for the podcast:funding tag, and there are two entries for that

And the remanining fields (9 of this writing) are for the value tag.  This module allows one to add up to 3 value recipients.  You can add the lnd address value, the name of the recipient and the split.

The split between recipients is supposed to add up to 100.  However this plugin isn't smart enough (yet) you'll have to manage that requirement.

The value tag and recipients are only currently settable for the whole podcast there is no feature (yet) to handle the the episode case.
