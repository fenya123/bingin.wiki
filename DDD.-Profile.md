# Profile

DDD Entity containing public information about the **User**. It is used to work with **User's** info, which he wants to be public in the system. It is linked to one and only one **User** entity.


### Avatar

Optional attribute of **Profile** entity. It is used to store, update and display **User's** avatar in the system. It works with images in one of the formats: png, jpg, jpeg. Image file size should not be greater than 10Mb.


### Name

Required attribute of **Profile** entity. It is used to keep verbose public available name of the **User**. For example "John Doe" or "i dont care". It is a string from 1 to 100 characters long. Available character are: `A-Z`, `a-z`, `'`, ` `, `-`, `.`, `(`, `)`.


### Description

Required attribute of **Profile** entity. It is used to keep **User's Profile** description which is available to any other user in the system. It is a string from 1 to 1000 characters long. Any characters are available.

***

> Link to the [discussion](https://github.com/fenya123/bingin/discussions/4).