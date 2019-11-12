This is the repository for the front end of our web dev fall 2019 final project. The backend code that can connect to the API is found here: https://github.com/MichaelPLucas/wbdv-f19-team1-project-backend

**What API are we using?** <br />
We are using the Petfinder API, which allows us to gain data pets available for adoption in the area. More information can be found here: https://www.petfinder.com/developers/

**What are our search criteria?** <br />
Currently for the prototype the user can select the type of animal they would like to search by from a drop down menu.

**What is being displayed on our search summary page?** <br />
The search summary page displays a set of animals available for adoption. It displayed basic information about them such as their name and a preview of their description. If an image is available, a photo of the pet will be shown. We also are displaying a 'like' button for each animal. Refresh the page to see a new set of available pets. This is also where the user inputs the animal type they would like to search by. If none are selected it will search for all animals.

**What is being displayed on our details page?** <br />
Currently, for simplicity in the prototype our backend is only returing the photo, breed, name, and description of selected animal. This information is being shown of the details page. If there was no photo provided, nothing is displayed.

**What are some example queries?**
* Get all animals: 
  * POST "https://wbdv-f19-team1-backend.herokuapp.com/api/" <br />
* Get animals that match given criteria (type dog): 
  * POST "https://wbdv-f19-team1-backend.herokuapp.com/api/" -d { 'type' : 'dog' } <br />
* Get animal with given id: 
  * GET "https://wbdv-f19-team1-backend.herokuapp.com/api/46536872" <br />
  * or go to address "https://wbdv-f19-team1-backend.herokuapp.com/api/46536872"

**Heroku Links** <br />
frontend: https://wbdv-f19-animal-adoption.herokuapp.com/ <br />
backend: https://wbdv-f19-team1-backend.herokuapp.com/

