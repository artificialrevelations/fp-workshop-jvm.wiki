## Prerequisites
- GIT
- at least JDK8 installed
- Gradle 5.x is a nice have (project contains gradle wrapper files)
- Kotlin 1.3 is a nice have (although Gradle should download everything required)
- IDE (although it's possible to work with the workshop material in an editor like Atom or VS Code, an IDE is preferred like Intelij IDEA, Eclipse or Netbeans)

## General instructions

1. Clone the repository `git clone https://github.com/ajoz/fp-workshop-jvm.git`
2. Go into the workshop directory `cd fp-workshop-jvm`
3. Run the gradle wrapper to download the appropriate version of Gradle `./gradlew assemble`

## Importing the workshop in Intelij IDEA (version 2018.3.4)

1. Install Gradle and Kotlin plugins (when installing the IDE or through `File > Settings > Plugins`)
2. Choose `Import Project`
![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/idea1.png)
3. Select `build.gradle` in the directory that the workshop was cloned to
![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/idea2.png)
4. Confirm the Gradle import (defaults should be fine)
![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/idea3.png)
5. Run the tests of any of the exercises.