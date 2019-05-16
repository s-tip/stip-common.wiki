## Tutorial

### Create New Post

* Log in to SNS

* Click "New" and modify a title (auto fill)

* Input content as follows:
```
I share my test CTI:
(your favorite ipv4 address)
(your favorite domain name)
(your favorite CVE number)
```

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

1. Create Community

　　Click Configuration -> Community in RS menu and create new community.

　　(e.g. "test community")

2. Upload STIX

　　Click Upload in RS menu and 
- Select the Community "test community"
- Select STIX file to upload
- Input Package Name (If you leave it blank, title will be set with STIX title)

　　Then click "Upload".

　　Click "List" in RS menu and confirm the uploaded STIX is listed.