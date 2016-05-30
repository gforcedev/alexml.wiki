Welcome to the alexml wiki!

To get started: 

  * Create a Libgdx project.

  * add the library in your libgdx build.gradle:

  * in the repositories section, add

  ```maven { url "https://dl.bintray.com/gforcedev/maven" }```

  * then in your core project, add

  ```compile "me.gforcedev.alexml:alexml:0.1"```

  * Done! Import your project into your ide as you normally would, and start using Alexml.

Then, once your xml is written it is a simple as:

  ```java
  Stage Stage = new Stage();

  AlexSprite mySprite = new alexSprite("mySprite.xml");

  stage.addActor(mySprite);
  ```