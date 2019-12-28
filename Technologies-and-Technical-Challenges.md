# Technologies and Technical Challenges

**1. Backend: MongoDB/Express**

The backend will consist of users, a list of their logged interests, and objects representing the potential suggestions.

_Technical Challenges:_

* API retrieval
  * Ensuring that the data we get from the API is what we want
  * Minimizing the number of API requests (consider caching used keywords)
  * Weighing the significance of a particular field for a given keyword (director vs. title)
* Duplicate entries in our backend
* Expanding this such that its modular enough to work with many types of different APIs

**2. Frontend: React/Redux/Node**

The frontend will possess a Redux state which will contain the current user, their interests, and an array of their suggestions as JSON objects.

Visually, the frontend will be a one-page application with a search bar, a login modal, and a collage of all the user’s recommendations (hopefully in an interesting way).

_Technical Challenges:_

* Mobile first development
* Data visualizations (recommendations)
* Updating the redux slice of state
* Never trust user input
