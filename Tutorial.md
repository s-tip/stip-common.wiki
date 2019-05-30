## Tutorial

### Create New Post

* Log in to SNS.

* Click "New" and modify a title (auto fill)

* Input content as follows:
```
I share my test CTI:
(your favorite ipv4 address)
(your favorite domain name)
(your favorite CVE number)
```

![Create Post](https://github.com/s-tip/stip-common/blob/images/SNS_createPost.PNG)

* Select your favorite TLP

* Select Sharing Range "All Users"

* Attach files (if needed)

　Multiple files can be attached.

* (Tips) Anonymous Post

　If you check "Post as Anonymous", the post will be created by Anonymous user. Default is unchecked.

* Then click "Post"

[CTI Element Extractor](https://github.com/s-tip/stip-common/wikis/Home#cti-element-extractor) extracts ipv4 address/domain name/CVE as STIX elements in your post. Confirm the result and click "Compose".

![CTI Element Extractor](https://github.com/s-tip/stip-common/raw/images/STIP_CTIEE.PNG)

Your post will be appeared on top of feed. You can view the post by clicking title and
- Download STIX/CSV/PDF (these files are automatically generated)
- Download attachment files (if attached)
- View in GV
- Like/unlike the post
- Input a comment

![New Post](https://github.com/s-tip/stip-common/raw/images/STIP_newpost.PNG)

### Upload STIX File

* Log in to RS and click "Upload" in menu.

![Upload STIX](https://github.com/s-tip/stip-common/blob/images/RS_upload_STIX.PNG)

* Choose "Community" for the STIX file that you are going to upload. In general, you had better give a "Community" name as CTI source. You can create new Community (e.g. "test community") by clicking "Configuration" -> "Community" in menu.

* Choose STIX file.

* Enter package name if you want to name it. If you leave it blank, title will be set with STIX title. Then click "Upload".

* Click "List" in RS menu and confirm the uploaded STIX is listed.

### More Information

[Configure](https://github.com/s-tip/stip-common/wiki/Configuration) S-TIP for the next step.