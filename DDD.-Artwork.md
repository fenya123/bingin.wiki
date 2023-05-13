# Artwork

DDD entity containing an artwork added by some **User** to the system. It is used to store and share **User's Artworks** across the system. All **User's** uploaded **Artworks** are visible to all other **Users** in the system. It is linked to one and only one **User** entity who uploaded this **Artwork**.


### Title

Required attribute of **Artwork** entity. It is used to keep a title of the **Artwork**. It is a string from 1 to 100 characters long. Any characters are available.


### Description

Optional attribute of **Artwork** entity. It is used to keep **User** provided description for his artwork. It is a string from 1 to 1000 characters long. Any characters are available.


### File

Required attribute of **Artwork** entity. It is used to store image file of the **Artwork**  made by some **User**. File should be an image in one of the following formats: png, jpg, jpeg. Image size should not be greater than 10Mb.

***

> Link to the [discussion](https://github.com/fenya123/bingin/discussions/5).