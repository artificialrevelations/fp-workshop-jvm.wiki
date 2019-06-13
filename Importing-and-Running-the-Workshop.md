## Prerequisites
- GIT
- at least JDK8 installed
- Gradle 5.x is a nice have (project contains gradle wrapper files)
- Kotlin 1.3 is a nice have (although Gradle should download everything required)
- IDE (although it's possible to work with the workshop material in an editor like Atom or VS Code, an IDE is preferred like Intelij IDEA, Eclipse or Netbeans)

## General instructions

1. Clone the repository `git clone https://github.com/ajoz/fp-workshop-jvm.git`
2. Go into the workshop directory `cd fp-workshop-jvm`
3. Go into the `kotlin` directory if you want to do Kotlin version of the exercises
4. Go into the `java` directory if you want to do Java version of the exercises
5. Run the gradle wrapper to download the appropriate version of Gradle `./gradlew assemble`

## Intelij IDEA

Valid for version 2018.3.4

1. Install Gradle and Kotlin plugins (when installing the IDE or through `File > Settings > Plugins`)
2. Choose `Import Project` ![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/idea1.png)
3. Select `build.gradle` in the directory that the workshop was cloned to ![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/idea2.png)
4. Confirm the Gradle import (defaults should be fine) ![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/idea3.png)
5. Run the tests of any of the exercises

## Netbeans IDE

Valid for version 10.0

Apache Netbeans 10 does not come with Gradle support out of the box, a plugin needs to be installed.

1. Run Netbeans IDE with JDK by using the `netbeans --jdkhome "your\path\to\jdk\"`
2. Add Netbeans 8.2 Distribution `http://updates.netbeans.org/netbeans/updates/8.2/uc/final/distribution/catalog.xml.gz`
3. Add Netbeans 8.2 Plugin Portal `http://plugins.netbeans.org/nbpluginportal/updates/8.2/catalog.xml.gz`
4. Install Gradle plugin ![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/netbeans1.png)
5. Open Project ![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/netbeans2.png)
6. Run the tests of any of the exercises

## Eclipse IDE

Valid for version Photon 4.8.0

1. Eclipse comes with a Gradle support out of the box (at least the version that can be installed through Ubuntu software)
2. Go to `File > Import > Gradle > Existing Gradle Project` ![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/eclipse1.png)
3. Confirm the defaults in the Grale Import Wizard ![](https://github.com/ajoz/fp-workshop-jvm/blob/master/wiki/img/importing-and-running/eclipse2.png)
4. Run the tests of any of the exercises.

## Visual Studio Code

1. Install Java Extension Pack
2. Install Language Support for Java (TM) by Red Hat (it installs other handy extensions)
3. Open the directory with the project
4. Wait for the Language Server to process the project files
5. Run the tests of any of the exercises