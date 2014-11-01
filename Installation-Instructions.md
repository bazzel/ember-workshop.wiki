Depending on the tag you're checking out, you need to do some front-end and back-end preperations.

> If you want to commit changes yourself or want to deploy the application to [[heroku|11.0.0-Build-and-Deploy-To-Heroku]], you need to fork this repo first.

For all tags:
* `git clone https://github.com/bazzel/ember-workshop`
* `git checkout <tag>` (`git tag` for a list of available tags)
* `cd ember-workshop/frontend`
* `npm install`
* `bower install`
* `ember server --proxy=http://localhost:3000`

For tag 6.x.x and up:
* `cd ember-workshop/backend`
* `bundle install`
* `bundle exec rake db:reset`
* `bundle exec rails s`

To test if you're application is running:
* Visit your app at http://localhost:4200

If the site shows up, you're ready to go.
