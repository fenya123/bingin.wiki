# Follower

DDD value-object defining "follower - followee" relationships between **Users** of the system. It contains two links - to the **User** which is considered as a "follower" and to the **User** considered as "followee".

The **User A** is followed by **User B** if and only if the **Follower** object exists and has link to **User A** as a "followee" and link to **User B** as a "follower".

Any **User** can follow any other **User** of the system except himself. **User** can follow more than one **User**. **User** can be followed by more than one **User**.

The list of the **User's Followers** is available to all other **Users** of the system.


### User

Required attribute of the **Follower** object. It contains a link to the existing **User** which is considered as a "follower".


### Followee

Required attribute of the **Follower** object. It contains a link to the existing **User** which is considered as a "followee", in other words - who is followed by the "follower" **User**.

***

> Link to the [discussion](https://github.com/fenya123/bingin/discussions/6).