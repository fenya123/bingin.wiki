# Profile

DDD Entity containing public information about the **Account**. It is used to work with **Account's** info, which he wants to be public in the system. It is linked to one and only one **Account** entity.


### Avatar

Optional attribute of **Profile** entity. It is used to store, update and display **Account's** avatar in the system. It works with images in one of the formats: png, jpg, jpeg. Image file size should not be greater than 10Mb.

### Background

Optional attribute of **Profile** entity. It is used to store, update and display background image of the **Profile**. It works with images in one of the formats: png, jpg, jpeg. Image file size should not be greater than 20Mb.

### Username

Required attribute of **Profile** entity. It is used to keep **Account's** profile name and serve as a public identifier for the **Account** on the platform. It has to be unique across the system. This name looks like an alias, for example `john_doe` or `great_artist95`. It is a string from 1 to 30 characters long. Available characters are: `a-z`, `_`, `0-9`. Username should start with a letter, and cannot contain uppercase letters.

### Info

Optional attribute of **Profile** entity. It is used to keep short public available info about **Account's Profile**. For example "John Doe" or "i dont care". It is a string from 1 to 100 characters long. Available character are: `A-Z`, `a-z`, `'`, ` `, `-`, `.`, `(`, `)`.


### Description

Optional attribute of **Profile** entity. It is used to keep **Account's Profile** verbose description which is available to any other account in the system. It is a string from 1 to 1000 characters long. Any characters are available.

***

> Link to the [discussion](https://github.com/fenya123/bingin/discussions/4).