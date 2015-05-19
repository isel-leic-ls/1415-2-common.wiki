# Deploying to Heroku

1. Create an [Heroku](https://www.heroku.com) free account

1. Follow the [Getting Started with Java on Heroku](https://devcenter.heroku.com/articles/getting-started-with-java#introduction) instructions, with the following differences:

  * On the "Introduction" step, there is no need to install Maven 3. We will be using a Gradle based build process instead.
  * On the "Prepare the app" step, use the [https://github.com/isel-leic-ls/1415-2-common](https://github.com/isel-leic-ls/1415-2-common.git) repository, instead of the [https://github.com/heroku/java-getting-started](https://github.com/heroku/java-getting-started).

  * On the "Deploy the app" step, the output of the `git push heroku master` command will be different, since we are using an alternative build process based on Gradle instead of on Maven.

 * On the "Define a Procfile" step, use the one already defined on the repository.