UML Diagram:
![](https://go.gliffy.com/go/share/image/sl92mmxyra7cebh825ay.png?utm_medium=live-embed&utm_source=custom)

Sequence Diagram:
![](https://go.gliffy.com/go/share/image/soh3oj0no9ijspo5nfle.png?utm_medium=live-embed&utm_source=custom)


## UML (Relationships)

### Domain Objects

Playlists and songs one to many composition relationship. While the same song can exist in multiple playlists, we are treating them as separate instances. Songs have submitters and votes that are specific to each playlist they are a part of.

Playlists and comments also have a one to many composition relationship. There can be many comments on a single playlists, and those comments cannot exist outside of their parent playlist. Comment also has a one to many relationship with itself, since a parent comment can have many response comments. Deleting a playlist would delete all of the comments associated with it.

Playlists and tags have a many to many aggregation relationship. A playlist can have many tags, and tags can have many playlists that they apply to. They can exist independently of one another; deleting a playlist will not delete the tags that describe it, and deleting a tag will not delete all of the playlists it applies to. 


### Users

Users have a many to many relationship with other users. Users have a list of people that they are following, and a list of people who are following them.

The User class is a user role but is also a generalization of several other user roles. Artists and Admin are users that have additional functionalities. 


### User to Domain Objects

Users have a list of playlists/comments/songs they have posted.


## Sequence Diagram (Interactions)

Users can:
* Publish playlists
* Delete their own playlists
* Add songs to playlists
* Add comments to playlists
* Vote on playlists, songs, and comments
* Follow other users
* Delete/Remove their own followers