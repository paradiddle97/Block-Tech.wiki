# Application and Database Structure

## Digital World Form
One of the two things the user can do is fill in what features their digital world should have and send it to the server. 
The user wil fill in the form with the following questions:
- Year: past, present or future
- Season: winter, spring, summer or fall
- Envoirement:  Sea, Forest, Desert, Mountains, Underground or Flat
- Size: small, medium or big

### Server Side
When the user fills in the form en submits is, the server will make a request to the database to filter the data and find the data that matches what the user has send to te server. The data in the databases has the same structure als the form but with some aditional data that can be send back to the user like an image url and a name as shown in the next image: 

<img width="508" alt="Scherm­afbeelding 2023-03-13 om 17 44 50" src="https://user-images.githubusercontent.com/112495196/224769067-e707dd9d-486d-4824-a743-080f8ff0a798.png">


When the request is done the database responds with a result or an error. The server wil send the user to the result page and if there is any data to be visualized and then the data will be put into an EJS template to show to back the user.

### Datamodel
Here you can see the client / server flow.
<img width="750" alt="structure" src="https://user-images.githubusercontent.com/112495196/224729030-f87477ba-f0c6-4232-88b6-d2963bc32da5.png">

## Suggestions Form
The second thing the user can do is send in a suggestion for other worlds. They can fill in their name, email and a sentence of te worlds requirements. 

### Server Side
When the user submits the form, the server will send the information to the database and send the user back to the homepage.

### Datamodel
Here you can see the client / server flow.
<img width="750" alt="Scherm­afbeelding 2023-03-13 om 17 32 26" src="https://user-images.githubusercontent.com/112495196/224768880-787f4b0a-7a14-4d0c-98fa-e0fe9561fc51.png">

## Data types
For my database I am using objects, with an ID and string information about the maps. The datatypes in the database matches with the form on the client-side. For the suggestions page the datatype will only be strings.

## Collections 
In my database I'm using two collections. In the first one, named maps is all the information about the maps and in the second one, named suggestions, are all the suggestions that the users send in.