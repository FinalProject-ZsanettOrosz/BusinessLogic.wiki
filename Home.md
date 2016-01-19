#Business Logic Service

## Heroku link: https://secret-forest-8470.herokuapp.com/sdelab

###Services

**PersonList**
Description: GET person list

Produces: JSON array of persons

Path: /persons

**Get one person**

Description: GET one person 

Produces: JSON object of a person

Path: /persons/{personID}

**Get a person's hisotry of a measurey type**

Description: GET one person's history regarding to a measure type

Produces: JSON array of historie

Path: /persons/{personID}/{measureType}

**Get a person's hisotry of a measurey type of an id**

Description: GET one history of a person regarding to a measure type

Produces: JSON object of history

Path: /persons/{personID}/{measureType}/{mid}


**Get a picture**

Description: GET one picture

Produces: text/plain url of a picture

Path: /goals/pic

**Post a new value**
	
Description: POST a new life status value

Produces: text/plain message

Path: /person/{personID}
