This Wiki should provide information to the Hivemind frontend team sufficient to clarify the expected structure of requests, as well as the current response structure. 

All requests should be POST requests directed to `https://hivemind-backend.herokuapp.com/graphql`

## Queries

### Get all posts

#### Sample request query

```
query {
  posts {
    id
    title
    image
    upvotes
    downvotes
    createdAt
    user {
      id
      username
      avatar
    }
  }
}
```

#### Sample response

```
{
  "data": {
    "posts": [
      {
        "id": "11",
        "title": "Dank abnormal madness amorphous swarthy squamous.",
        "image": "https://loremflickr.com/690/349/bees,beehive",
        "upvotes": 7,
        "downvotes": 6,
        "createdAt": "2021-08-28T19:53:39Z",
        "user": {
          "id": "14",
          "username": "Halfred Greenhand",
          "avatar": "https://loremflickr.com/192/230/bear"
        }
      },
      {
        "id": "12",
        "title": "Mortal antiquarian gibbous daemoniac gambrel indescribable.",
        "image": "https://loremflickr.com/333/671/bees,beehive",
        "upvotes": 10,
        "downvotes": 6,
        "createdAt": "2021-08-28T19:53:39Z",
        "user": {
          "id": "14",
          "username": "Halfred Greenhand",
          "avatar": "https://loremflickr.com/192/230/bear"
        }
      },
      {
        "id": "24",
        "title": "Squamous hideous abnormal dank noisome.",
        "image": "https://loremflickr.com/348/222/bees,beehive",
        "upvotes": 9,
        "downvotes": 9,
        "createdAt": "2021-08-28T19:53:39Z",
        "user": {
          "id": "15",
          "username": "Beregond",
          "avatar": "https://loremflickr.com/119/211/bear"
        }
      }
    ]
  }
}
```

### Get a specific user's posts

#### Sample request query

```
query {
  userPosts(userId: 14) {
    id
    title
    image
    upvotes
    downvotes
    createdAt
    user {
      id
      username
      avatar
    }
  }
}
```

#### Sample response

```
{
  "data": {
    "userPosts": [
      {
        "id": "11",
        "title": "Dank abnormal madness amorphous swarthy squamous.",
        "image": "https://loremflickr.com/690/349/bees,beehive",
        "upvotes": 7,
        "downvotes": 6,
        "createdAt": "2021-08-28T19:53:39Z",
        "user": {
          "id": "14",
          "username": "Halfred Greenhand",
          "avatar": "https://loremflickr.com/192/230/bear"
        }
      },
      {
        "id": "12",
        "title": "Mortal antiquarian gibbous daemoniac gambrel indescribable.",
        "image": "https://loremflickr.com/333/671/bees,beehive",
        "upvotes": 10,
        "downvotes": 6,
        "createdAt": "2021-08-28T19:53:39Z",
        "user": {
          "id": "14",
          "username": "Halfred Greenhand",
          "avatar": "https://loremflickr.com/192/230/bear"
        }
      },
      {
        "id": "13",
        "title": "Stygian furtive noisome gambrel effulgence decadent tentacles foetid unnamable.",
        "image": "https://loremflickr.com/595/470/bees,beehive",
        "upvotes": 1,
        "downvotes": 6,
        "createdAt": "2021-08-28T19:53:39Z",
        "user": {
          "id": "14",
          "username": "Halfred Greenhand",
          "avatar": "https://loremflickr.com/192/230/bear"
        }
      }
    ]
  }
}
```

### Get post details

#### Sample request query

```
query {
  post(id: 1) {
    id
    title
    description
    image
    upvotes
    downvotes
    user {
      id
      username
      avatar
    }
    comments {
      id
      content
      upvotes
      downvotes
      user {
        id
        username
        avatar
      }
    }
  }
}
```

#### Sample response

```
{
  "data": {
    "post": {
      "id": "1",
      "title": "Gibbous ululate cat unutterable daemoniac antediluvian.",
      "description": "Noisome accursed singular daemoniac gibbous manuscript immemorial. Cat unutterable spectral indescribable. Loathsome hideous ululate furtive madness. Antiquarian amorphous foetid. Gambrel ululate antediluvian daemoniac.",
      "image": "https://loremflickr.com/333/615/bees,beehive",
      "upvotes": 6,
      "downvotes": 7,
      "user": {
        "id": "1",
        "username": "Moro Burrows",
        "avatar": "https://loremflickr.com/110/180/bear"
      },
      "comments": [
        {
          "id": "1",
          "content": "Before I do your bidding, manling, I must cleanse the way between us. You've put a water burden on me that I'm not sure I care to support. But we Fremen pay our debts",
          "upvotes": 2,
          "downvotes": 6,
          "user": {
            "id": "2",
            "username": "Carcharoth",
            "avatar": "https://loremflickr.com/125/104/bear"
          }
        },
        {
          "id": "2",
          "content": "A popular man arouses the jealousy of the powerful.",
          "upvotes": 6,
          "downvotes": 1,
          "user": {
            "id": "2",
            "username": "Carcharoth",
            "avatar": "https://loremflickr.com/125/104/bear"
          }
        },
        {
          "id": "3",
          "content": "To attempt an understanding of Muad'Dib without understanding his mortal enemies, the Harkonnens, is to attempt seeing Truth without knowing Falsehood. It is the attempt to see the Light without knowing Darkness. It cannot be.",
          "upvotes": 3,
          "downvotes": 4,
          "user": {
            "id": "2",
            "username": "Carcharoth",
            "avatar": "https://loremflickr.com/125/104/bear"
          }
        }
      ]
    }
  }
}
```
## Mutations

## Create a new post

#### Sample request mutation

```
mutation createPost($input: CreatePostInput!) {
  createPost(
    input: $input
  ) {
    id
    title
    description
    image
    upvotes
    downvotes
    createdAt
    updatedAt
    user {
      id
      username
      avatar
    }   
  }
}
```

And the `$input` variable should look like (JSON):

```json
{"input": {
  "title": "Help! A swarm!",
  "description": "Holy swarmoly, I could use a hand here!",
  "image": "https://loremflickr.com/119/211/swarm",
  "userId": 14
}}
```

#### Sample response

```
{
  "data": {
    "createPost": {
      "id": "32",
      "title": "Help! A swarm!",
      "description": "Holy swarmoly, I could use a hand here!",
      "image": "https://loremflickr.com/119/211/swarm",
      "upvotes": null,
      "downvotes": null,
      "createdAt": "2021-08-28T21:10:57Z",
      "updatedAt": "2021-08-28T21:10:57Z",
      "user": {
        "id": "14",
        "username": "Halfred Greenhand",
        "avatar": "https://loremflickr.com/192/230/bear"
      }
    }
  }
}
```

## Create a new comment on a post

#### Sample request mutation

```
mutation createComment{
  createComment(input:{
    content: "Bzzzz I'm a bee!"
    userId: 1
    postId: 1
    }
  ){
    content
    upvotes
    downvotes
    user {
      id
      username
      avatar
    }
  }
}
```

#### Sample response

```
{
  "data": {
    "createComment": {
      "content": "Bzzzz I'm a bee!",
      "upvotes": null,
      "downvotes": null,
      "user": {
        "id": "1",
        "username": "Moro Burrows",
        "avatar": "https://loremflickr.com/110/180/bear"
      }
    }
  }
}
```
