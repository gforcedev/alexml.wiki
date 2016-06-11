# Building Alex

- To build the editor:
  * Delete everything in desktop/build/libs
  * Open a terminal (cmd on windows)
  * CD into the root directory (containing core, desktop, alexml, etc)
  * Edit the build.gradle file so that it contains the current version (inside the allprojects section)
  * ./gradlew desktop:dist (on windows, remove the ./ from the beginning)
  * Copy the data folder in core/assets to desktop/build/libs
  * Copy the README and LICENSE files to desktop/build/libs
  * Rename desktop/build/libs to: alexml-v<the version name>
  * Zip up the folder, calling the file: alexml-v<the version name>.zip
  * Publish release to Github.

- Remember that you can just follow the instructions [Here](https://github.com/libgdx/libgdx/wiki/Gradle-and-Intellij-IDEA) if you want to run your project from in the ide, this is just for building the releases.