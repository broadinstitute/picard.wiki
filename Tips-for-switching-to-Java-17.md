## Java 17

Picard now requires Java 17 to both build and run, so you’ll need to install a version 17 JDK. I’d recommend using “brew” to install JDKs on Macs, and “jenv” to manage changin between Java versions on the command line - this is handy if you need to switch between projects that use different versions of Java).

We have tested with the [Adoptium](https://adoptium.net/) JDK known as [temurin](https://projects.eclipse.org/projects/adoptium.temurin). To install temurin with brew, do:

`brew tap homebrew/cask-versions`

`brew install --cask temurin17`

## IntelliJ:

There are 3 places in IntelliJ where you may need to make changes.

1) Project structure:

Go to File/Project Structure, then choose “Project” under “Project Settings”. You’ll need to update both “SDK”  (point to your local Java 17 JDK), and “Language Level” (choose "17 - Sealed types, always strict floating point semantics"):

<img width="869" alt="Screen Shot 2023-02-14 at 2 10 01 PM" src="https://user-images.githubusercontent.com/10062863/218834037-279b84bb-502f-44fa-b2aa-324390498763.png">

2) Java plugin:

Go to Preferences/Build Execution Deployment/Compile/Java Compile:

<img width="961" alt="Screen Shot 2023-02-14 at 2 14 13 PM" src="https://user-images.githubusercontent.com/10062863/218834860-6e6826cf-159c-422e-9fa3-f875232bdf52.png">

Set the "project bytecode version" to 17.

3) Gradle plugin:

Go to Preferences/Build Execution Deployment/Build Tools/Gradle. Update the “Gradle JVM” to use a Java 17 JVM. If you don’t do this, you may get errors when refreshing build.gradle.

<img width="1000" alt="Screen Shot 2023-02-14 at 2 15 51 PM" src="https://user-images.githubusercontent.com/10062863/218835212-3e1f6163-a609-4da1-b4aa-5dc12cbbc105.png">

Make sure to refresh gradle in the gradle tab after making these changes.
