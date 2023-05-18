We need to have small scope of features to develop MVP as fast as we can and drop it to the end users for testing. MVP should have only core functionality which is required for application to exist and satisfy simple usage scenarios.

The main idea behind this application is sharing artworks. So the core of the application and the MVP as well is an ability for artists to add their artworks to the profile and for other people to follow those artists.

Below will be a brief description of main features which our MVP must provide to be considered a Minimum Viable Product.


1. **[User](https://github.com/fenya123/bingin/wiki/DDD.-User)**

   Almost any usage scenario will require a user to be identified in the system. It will allow clients to work from their name, have its own content, bookmarks, preferences and so on.

   For the MVP we can provide a simple authorization via login/password pairs. Each user will be uniquely identified by the login.


2. **[Profile](https://github.com/fenya123/bingin/wiki/DDD.-Profile)**

   Each user should have its own profile which will contain some information about the person who owns this profile and its own bookmarks and favourites as well.

   For the MVP we can provide users an ability to add following information to their profiles: "Avatar", "Name", "Description".


3. **[Artwork](https://github.com/fenya123/bingin/wiki/DDD.-Artwork)**

   The platform is supposed to be a place where artists can share their work, so we need to provide them an ability to store and share their artworks.

   As a part of MVP we can implement simple file store/load processing to the artworks. Artworks will be visible for everyone in the artist's profile. Artist will have an ability to add new artworks to its own profile.


4. **[Follower](https://github.com/fenya123/bingin/wiki/DDD.-Follower)**

   The platform will also provide an ability to follow (and probably subscribe to) the favourite artists to keep track of their work for anyone who is interested in it.

   Each profile will have a list of users which is followed by and list of followers as well. So each user can go to its favourite artist from the favourites list in its own profile.


5. **Search**

   We need to provide an easy way for users to find their favourite artists on the platform. For that purpose we need to add an ability to search artists by their name or login

   Searching by name or login can be enough for MVP.

6. **Feed**. 

   Since core functionality of our service is sharing artworks and following artists, there should be a convenient way to see updates from followed artists. Feed page will contain a list of all recently uploaded artworks from user's favourite artists.

***

> Link to the page [discussion](https://github.com/fenya123/bingin/discussions/1).