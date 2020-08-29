# [Welcome to Movie Recommendation Backend Wiki!](https://github.com/Team-Tomato/Movie_Recommendation_Backend/wiki/Home/_edit#welcome-to-the-movie-recommendation-backend-wiki)

### [System Architecture](https://github.com/Team-Tomato/Movie_Recommendation_Backend/wiki/Home/_edit#system-architecture)
![Sys Arch](https://github.com/Team-Tomato/Movie_Recommendation_Backend/blob/master/Images/SystemArchitecture.jpg?raw=true)

&nbsp;&nbsp; Google action intents are developed using the dialogflow and in the default webhook, they are not allowing to consume an external host API. Here we are made to use either firebase or other server for full webhook functionality of G Actions. 

&nbsp;&nbsp; Using cosine similarity, the model suggests movies based on the content. It's a kind of content-based movie recommendation. Data was collected from an external service provider using the scripts written in the [Data Collector](https://github.com/Team-Tomato/Movie_Recommendation_Backend/tree/master/Data%20Collecter) folder. Data are fed to the Flask server, express server which was deployed in glitch will consume the flask server 3 API's and send responses to the G action requests.  

### [To do](https://github.com/Team-Tomato/Movie_Recommendation_Backend/wiki/Home/_edit#to-do)
- [ ] Collect all movie data from 2000 to 2020
- [ ] Convert to Js model using Tensorflow
- [ ] Improve the recommender core system to colloborative system


### [Useful links](https://github.com/Team-Tomato/Movie_Recommendation_Backend/wiki/Home/_edit#useful-links)
* [Glitch deployed URL](https://glitch.com/~movie-recommendation-system)
* Glitch and G Action console can be accessed from teamtomato.dev@gmail.com

### [Further improvements](https://github.com/Team-Tomato/Movie_Recommendation_Backend/wiki/Home/_edit#further-improvements)
Image for next arch

### [References](https://github.com/Team-Tomato/Movie_Recommendation_Backend/wiki/Home/_edit#references)
* [Recommender with NLP](https://towardsdatascience.com/how-to-build-from-scratch-a-content-based-movie-recommender-with-natural-language-processing-25ad400eb243)
* [Google Codelab 1](https://codelabs.developers.google.com/codelabs/actions-builder-1/index.html?index=..%2F..index)
* [Google Codelab 2](https://codelabs.developers.google.com/codelabs/actions-builder-2/index.html?index=..%2F..index)
