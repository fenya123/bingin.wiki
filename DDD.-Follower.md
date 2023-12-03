# Follower

DDD value-object defining "follower - followee" relationships between **Accounts** of the system. It contains two links - to the **Account** which is considered as a "follower" and to the **Account** considered as "followee".

The **Account A** is followed by **Account B** if and only if the **Follower** object exists and has link to **Account A** as a "followee" and link to **Account B** as a "follower".

Any **Account** can follow any other **Account** of the system except himself. **Account** can follow more than one **Account**. **Account** can be followed by more than one **Account**.

The list of the **Account's Followers** is available to all other **Accounts** of the system.


### User

Required attribute of the **Follower** object. It contains a link to the existing **Account** which is considered as a "follower".


### Followee

Required attribute of the **Follower** object. It contains a link to the existing **Account** which is considered as a "followee", in other words - who is followed by the "follower" **Account**.

***

> Link to the [discussion](https://github.com/fenya123/bingin/discussions/6).