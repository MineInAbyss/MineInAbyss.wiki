# I want to help but don't know how to code!

This guide will explain how to set up IntelliJ to start learning Java, and after a bit of time, Kotlin. We will be using the EduTools plugin for IntelliJ, with Jetbrains' introduction to Java guide, as well as the Kotlin Koans to transition from Java to Kotlin.

### Should I learn Java or Kotlin first?

Kotlin is based on Java, and the two can work together, but there are less guides for learning to program from 0 in Kotlin than there are for Java. However, there are many great guides for transitioning from Java to Kotlin, as well as a built-in automatic converter in IntelliJ. Java also has less fancy features and is less overwhelming at first (and makes you appreciate Kotlin's features even more when you get to them :p).

### Setting up

- Install [IntelliJ Community Edition](https://www.jetbrains.com/idea/download/#section=windows) (this is what you code in).
- [Set up your JDK](https://www.jetbrains.com/help/idea/sdk.html#set-up-jdk), I recommend downloading AdoptOpenJDK 1.8 straight from the menu in IntelliJ.
- [Set up EduTools](https://www.jetbrains.com/help/education/install-edutools-plugin.html).

### Choosing courses from EduTools

- Open the course menu `File > Learn and Teach > Browse Courses`.
- Go on the Stepik tab.
- Select `Java. Introduction` (you might want to go up through the other Java courses later, especially the one on classes).
- Create and log into a Stepik account.
- Start the course!

### For Kotlin

Same as before, go into the `Community Courses` tab, and select and start Kotlin Koans!

# Future

### Learning to write Spigot plugins

Once you have a basic understanding of Java, look around for a spigot development guide. I don't have anything specific to recommend. You may also look around some of our plugins to see how we do things. We've made some useful libraries for things like commands that you won't see on other guides.

Until a proper guide is available, here's a list of additional things you might want to learn after you know some Java/Kotlin:

- Basic use of git/GitHub (forking, making PRs, using IntelliJ's built-in git tools)
- Gradle basics
- Debugging in IntelliJ

In general, there will also be some more specific stuff you'll learn depending on the project you work on, but the great thing is, you can do that as you contribute! 

# Finding things to work on

If you don't know what to work on, asking us in `#plugin-dev` or looking around issues in different repos are the best ways of finding things to do. Some issues are marked as `good first issue` or `help wanted`, those are the ones you should look out for! Comment on them or tell us in Discord that you want to work on them, and we can assign the issue to you and help out.

You can also take a look at some [projects](https://github.com/orgs/MineInAbyss/projects) to see more issues at once.

Currently the issues aren't very organized, as not many are being created, but once the relic and mob systems are done we'll likely start to focus on this a lot more. For example, with issues for new relics and mob behaviours that should be more simple but rewarding to work on!