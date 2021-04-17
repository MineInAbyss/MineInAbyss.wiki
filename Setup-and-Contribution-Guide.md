# Intro

This guide will explain the setup and build our plugins, as well as general code expectations for contributions.

- We collaborate through GitHub and manage our issues using [GitHub projects](https://github.com/orgs/MineInAbyss/projects). 
- For more general info on contributions check out https://mineinabyss.com/contributing. 
- If you are new to git or GitHub, check out https://guides.github.com/.

# Setup

### Server setup

You will need a working Spigot/Paper server if you wish to test plugins. Some plugins currently require Paper, which provides considerably better performance than Spigot. Get the [Paper jar](https://papermc.io/downloads), then install Paper with [this guide](https://paper.readthedocs.io/en/latest/server/getting-started.html). 

#### Plugin dependencies

[KotlinSpice](https://github.com/MineInAbyss/KotlinSpice) is a library we've made that provides us with shared dependencies between plugins. We do this to avoid shading the Kotlin standard library to every plugin. *I have looked at switching to [pdm](https://github.com/knightzmc/pdm) for our Minecraft plugins, but it appears to be rather buggy currently.*

You may download a plugin jar for KotlinSpice by going onto the CI workflow, downloading the artifact, and unzipping it. We will eventually have automatic releases set up.

Some plugins require extra dependencies, most often ProtocolLib. We will try to list them on each plugin's README page.

# Building

We use Gradle for all our Kotlin/Java project. You do not need to install gradle, everything will be set up for you in one command! However, we highly recommend using IntelliJ as your IDE if you wish to contribute, as it's made by the same company makes Kotlin.

- Clone the repository in question.
- Enter the project directory.
- Build the project with gradle:
    * Linux/OSX: `./gradlew build`
    * Windows: `gradlew.bat build`
    * IntelliJ: Nice in-depth guide [here](https://www.jetbrains.com/help/idea/getting-started-with-gradle.html).
- Copy the jar from `build/libs` to the server plugin directory.
- Update the config files based on the samples to work for your use case.

### Automatic copyJar

Most of our projects automatically copy the generated jar to a specified `plugin_path`. To specify it globally:

- Create and open `~/.gradle/gradle.properties` (`~` being your user directory).
- Add `plugin_path=path/to/my/server/plugins`.
- Ensure you use `/` and not `\`.

### Composite builds

We use Gradle's composite builds to work on two projects at once. Most of our projects have config options in the `gradle.properties` to include certain local projects. This makes working on two projects at once super convenient. The projects must be cloned to the same folder, i.e.:

```
Projects
└───DeeperWorld
└───MineInAbyss
```

# Contributing

In general:
- Find and issue to work on in the projects page.
  - Comment on it saying you wish to take it up. We will assign you to it shortly.
- Fork the project in question and set it up locally.
- Try to make a new branch for each feature you add.
- Open a Pull Request and wait for us to review!

### Idofront: our shared utils library

Idofront is a library we share between most of our plugins that adds helper functions, a command DSL, and more. Be sure to check out its [wiki](https://github.com/MineInAbyss/Idofront/wiki)!

### Code style guide

We follow the style guide set out by IntelliJ's autoformatter. This has recently been updated to the [Android Kotlin Style Guide](https://developer.android.com/kotlin/style-guide) so make sure you switch to it if you get the prompt.

<details>
  <summary>Alternatively, edit it in settings as follows:</summary>
  <img src="https://user-images.githubusercontent.com/16233018/115119043-6d144600-9f74-11eb-9ec2-59d1d5bcb42c.png" width="800">
</details>

By default you may run the formatter with `Ctrl+Alt+L`. If the formatter makes no changes, we generally wont ask you to make any more specific style changes.

We have looked at setting up ktlint before but there are currently no plans to strictly enforce code style.

# Extra info

### Workflows and GitHub Packages

Some of our projects have CI and GitHub Package publish workflows. GitHub packages acts like a maven repo for us to publish to, though sadly they require authentication even for public packages normally. I originally made a gradle plugin called [gpr-for-gradle](https://github.com/0ffz/gpr-for-gradle) which automatically authenticates and configure these package repos, but it's rather inconvenient for others to use.

We have recently set up our own maven repo at https://repo.mineinabyss.com and most of our packages will migrate to there.

### Shared gradle

We share some basic config in the [shared-grade](https://github.com/MineInAbyss/shared-gradle) repo by using the `apply` block.
