# Lab 4 - From Relational Schema to Document Databases
This lab will meet the following objectives:

1.  Distinguish the difference between a relational and non-relational database schema.

2.  Interpret JavaScript object notation(JSON) data exchange format

## Instructions
For this lab, you'll explore the process of converting a relational database schema into a non-relational document schema suitable for MongoDB. You'll work with the given Album and Artist tables and learn to represent the data in JSON format.

![alt text](https://instructorc.github.io/site/slides/database/images/general/album_artist_erd.PNG)

You will use the README.md file to document your JSON code using the data listed below.
```
artistID,artistName
1,'Marvin Gaye'
2,'The Beach Boys'
3,'Joni Mitchell'
4,'Stevie Wonder'
5,'The Beatles'
6,'Nirvana'
7,'Fleetwood Mac'
8,'Prince and the Revolution'
9,'Bob Dylan'
10,'Lauryn Hill'
11,'Michael Jackson'
12,'Aretha Franklin'
13,'The Rolling Stones'
14,'Public Enemy'
15,'The Clash'
16,'Kanye West'
17,'Kendrick Lamar'

albumID,album_name,album_release_year,album_genre,album_artistID
1,'What's Going On',1971,'soul',1
2,'Pet Sounds',1966,'pop',2
3,'Blue',1971,'folk',3
4,'Songs in the Key of Life',1976,'funk',4
5,'Abbey Road',1969,'rock',5
6,'Nevermind',1991,'rock',6
7,'Rumours',1977,'rock',7
8,'Purple Rain',1984,'funk',8
9,'Blood on the Tracks',1975,'rock',9
10,'The Miseducation of Lauryn Hill',1998,'r&b',10
11,'Revolver',1966,'rock',5
12,'Thriller',1982,'pop',11
13,'I Never Loved a Man the Way I Love You',1967,'soul',12
14,'Exile on Main Street',1972,'rock',13
15,'It Takes a Nation of Millions to Hold Us Back',1988,'rap',14
16,'London Calling',1979,'rock',15
17,'My Beautiful Dark Twisted Fantasy',2010,'rap',16
18,'Highway 61 Revisited',1965,'rock',9
19,'To Pimp a Butterfly',2015,'rap',17
```

## Requirements

### Deliverable 1 - Data Definition Language (12 Points)

The following JSON array contains one document for each artist and embeds that artist's album or albums. This represents the one-to-many relationship between **ARTIST** and **ALBUM** by placing the related albums inside the corresponding artist document.

```json
[
  {
    "artistName": "Marvin Gaye",
    "albums": [
      {
        "albumID": 1,
        "album_name": "What's Going On",
        "album_release_year": 1971,
        "album_genre": "soul"
      }
    ]
  },
  {
    "artistName": "The Beach Boys",
    "albums": [
      {
        "albumID": 2,
        "album_name": "Pet Sounds",
        "album_release_year": 1966,
        "album_genre": "pop"
      }
    ]
  },
  {
    "artistName": "Joni Mitchell",
    "albums": [
      {
        "albumID": 3,
        "album_name": "Blue",
        "album_release_year": 1971,
        "album_genre": "folk"
      }
    ]
  },
  {
    "artistName": "Stevie Wonder",
    "albums": [
      {
        "albumID": 4,
        "album_name": "Songs in the Key of Life",
        "album_release_year": 1976,
        "album_genre": "funk"
      }
    ]
  },
  {
    "artistName": "The Beatles",
    "albums": [
      {
        "albumID": 5,
        "album_name": "Abbey Road",
        "album_release_year": 1969,
        "album_genre": "rock"
      },
      {
        "albumID": 11,
        "album_name": "Revolver",
        "album_release_year": 1966,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Nirvana",
    "albums": [
      {
        "albumID": 6,
        "album_name": "Nevermind",
        "album_release_year": 1991,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Fleetwood Mac",
    "albums": [
      {
        "albumID": 7,
        "album_name": "Rumours",
        "album_release_year": 1977,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Prince and the Revolution",
    "albums": [
      {
        "albumID": 8,
        "album_name": "Purple Rain",
        "album_release_year": 1984,
        "album_genre": "funk"
      }
    ]
  },
  {
    "artistName": "Bob Dylan",
    "albums": [
      {
        "albumID": 9,
        "album_name": "Blood on the Tracks",
        "album_release_year": 1975,
        "album_genre": "rock"
      },
      {
        "albumID": 18,
        "album_name": "Highway 61 Revisited",
        "album_release_year": 1965,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Lauryn Hill",
    "albums": [
      {
        "albumID": 10,
        "album_name": "The Miseducation of Lauryn Hill",
        "album_release_year": 1998,
        "album_genre": "r&b"
      }
    ]
  },
  {
    "artistName": "Michael Jackson",
    "albums": [
      {
        "albumID": 12,
        "album_name": "Thriller",
        "album_release_year": 1982,
        "album_genre": "pop"
      }
    ]
  },
  {
    "artistName": "Aretha Franklin",
    "albums": [
      {
        "albumID": 13,
        "album_name": "I Never Loved a Man the Way I Love You",
        "album_release_year": 1967,
        "album_genre": "soul"
      }
    ]
  },
  {
    "artistName": "The Rolling Stones",
    "albums": [
      {
        "albumID": 14,
        "album_name": "Exile on Main Street",
        "album_release_year": 1972,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Public Enemy",
    "albums": [
      {
        "albumID": 15,
        "album_name": "It Takes a Nation of Millions to Hold Us Back",
        "album_release_year": 1988,
        "album_genre": "rap"
      }
    ]
  },
  {
    "artistName": "The Clash",
    "albums": [
      {
        "albumID": 16,
        "album_name": "London Calling",
        "album_release_year": 1979,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Kanye West",
    "albums": [
      {
        "albumID": 17,
        "album_name": "My Beautiful Dark Twisted Fantasy",
        "album_release_year": 2010,
        "album_genre": "rap"
      }
    ]
  },
  {
    "artistName": "Kendrick Lamar",
    "albums": [
      {
        "albumID": 19,
        "album_name": "To Pimp a Butterfly",
        "album_release_year": 2015,
        "album_genre": "rap"
      }
    ]
  }
]
```

### Deliverable 2 - Reflection on relational and non-relational database schemas (3 Points)

A relational database organizes the album and artist data into separate tables with a clear schema. The `ARTIST` table stores each artist once, while the `ALBUM` table uses an artist foreign key to connect albums to their artists. This approach reduces duplicated artist names and makes updates more consistent, but it requires a join whenever an application needs an artist together with all of its albums. It is also less flexible when album documents need different optional fields because the table columns must be predefined.

A document database such as MongoDB can store each artist as one JSON-style document with an embedded `albums` array. This design is a natural fit when applications usually read an artist and its albums together because the data can be retrieved from one document without a join. It is also easier to add fields or nested data over time. The disadvantage is possible data duplication and less enforcement of relationships: for example, embedding an artist name into every album would duplicate it, and embedded albums cannot be updated independently without locating the parent artist document. For this small data set, embedding is simple and readable, while a relational model may be better if albums need to be shared across multiple artists or queried and updated as separate records frequently.


## Submission Guidelines

For this lab, you will only need to update your repository README.md file with the responses for both Deliverable 1 and 2.
Once you have completed both deliverables above, you will need to submit the link to your repository for lab4 prior to the due date and time listed. 

