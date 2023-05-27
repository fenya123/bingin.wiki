# Post

DDD entity containing a post added by some **User** to the platform. It is used to store, share, rate and discuss **User's** artworks across the system. **User's** uploaded **Posts** are visible to all other **Users** in the system if they're not "private". **User** can create a **Private Posts** which will be visible only to the **Followers** of this **User**. A **Post** is linked to one and only one **User** entity who uploaded this **Post**, this user can be considered as **Post Author**.


### Title

Optional attribute of **Post** entity. It is used to keep a title of the **Post**. It is a string from 1 to 100 characters long. Any characters are available.


### Description

Optional attribute of **Post** entity. It is used to keep **User** provided description for his post. It is a string from 1 to 1000 characters long. Any characters are available.


### File

Required attribute of **Post** entity. It is used to store full-size image file of the **Post**  made by some **User**. File should be an image in one of the following formats: png, jpg, jpeg. Image size should not be greater than 200Mb. This file will be available for **Users** of the system for downloading full-size image.


### Preview

Required attribute of **Post** entity. It is used to store a compressed image of **Post File**. This file will be used to display image on the platform. File should be an image in one of the following formats: png, jpg, jpeg. Image size should not be greater than 200Mb.


***

> Link to the [discussion](https://github.com/fenya123/bingin/discussions/5).