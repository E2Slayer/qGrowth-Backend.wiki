# Gardens/Trees
A List of APIs related to Gardens/Trees

## Create a Gardens/Trees
POST a json to ./gardens or ./trees 

Structure of the Garden Object
```
{
    name: String,
    owner: { type: Schema.Types.ObjectId, ref: 'Users', required: true },
    ownedTrees: [{ type:Schema.Types.ObjectId, ref:'Trees'}],
    points: Number
}
```

Structure of the Tree Object
```
{
    name: String,
    type: Number,
    level: Number,
    points: Number,
    x: Number,
    y: Number
}
```


### Example
```json
POST https://qgrowth-backend.herokuapp.com/gardens
Content-Type: application/json

{
    "name": "insomnia",
    "owner": "5e7fade93aeac346681668e4",
    "ownedTrees": ["5e7fa803187384425bfec3b5","5e7fa803187384425bfec3b6"],
    "points": 6000
}
```

## Get the List of all current Users
GET ./gardens or ./trees 

You must use the authorization you have gotten from Auth in order to retrieve data. 
Otherwise, you will get the 401 respond.

### Example
```json
GET localhost:3600/users

```

### Result
```json
[
  {
    "_id": "5e81577f98d2830017752422",
    "x": 207,
    "y": 355,
    "type": 0,
    "level": 0,
    "__v": 0,
    "id": "5e81577f98d2830017752422"
  },
  {
    "_id": "5e81578798d2830017752423",
    "x": 178,
    "y": 262,
    "type": 1,
    "level": 0,
    "__v": 0,
    "id": "5e81578798d2830017752423"
  },
  {
    "_id": "5e81578898d2830017752424",
    "x": 183,
    "y": 11,
    "type": 2,
    "level": 0,
    "__v": 0,
    "id": "5e81578898d2830017752424"
  },
```

# Search/Update/Delete a Garden/Tree data

## Get a Garden/Tree
GET ./gardens/:id
GET ./trees/:id
Replace ":id" with the id that you are looking for


## Update a Garden/Tree
PATCH ./gardens/:id
PATCH ./trees/:id
Replace ":id" with the id that you are looking for

Use a json to describe which element you want to modify


## Delete a User
DELETE ./gardens/:id
DELETE ./trees/:id
Replace ":id" with the id that you are looking for

