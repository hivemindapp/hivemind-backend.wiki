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

## Mutations

## Create a new post

#### Sample request mutation

```
mutation createPost {
  createPost(input: {
      title: "Help! A swarm!"
      description: "Holy swarmoly, I could use a hand here!"
      image: "https://loremflickr.com/119/211/swarm"
      userId: 14
    }
  ){ 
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
