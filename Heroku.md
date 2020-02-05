## # Hero... what?
Heroku is a **cloud platform as a service (PaaS)** supporting several programming languages. Applications that are run on Heroku typically have a unique domain (typically "applicationname.herokuapp.com") used to route **HTTP requests** to the correct dyno. Heroku's Git server handles application repository pushes from permitted users.

## Why our eleccion?
Main reason is because it's free. Extremly easy to deploy and add resources as database, etc.

`$ heroku login`

`$ git add .`

`$ git commit -am "make it better"`

`$ git push heroku master`

That's all!

Unfortunately it also has its **limitations**, for example elasticsearch is not free(67$), Redis it's free, but depends on sidekiq based on linux systems, our environment was made completelty on windows OS.

We were looking for an environment that allowed us to expose an api quickly and without complications, even we can use our bash console as the environment we use actually

## Try it!
Url a heroku, recomiendo postman bla bla bla