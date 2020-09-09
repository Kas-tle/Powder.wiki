This guide will assume a base level familiarity with command line interfaces. It will also assume that you are using the CLI variant of Maven. You may opt to use your own IDE, but it will not be covered by these instructions.

## Prerequisites

* [Git](https://git-scm.com/)
* [Maven](https://maven.apache.org/)
* [Github Token](https://docs.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-apache-maven-for-use-with-github-packages#authenticating-to-github-package-registry)
* [Java 8](https://java.com/en/download/faq/java8.xml)

## Setting up the Github Towny Repository

### Why do we need this?

Towny is a special snowflake which, for reasons I do not care to understand, uses Github Packages to host its Maven repository. As a result, you need a [Github Token](https://docs.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-apache-maven-for-use-with-github-packages#authenticating-to-github-package-registry) to access it. Please refer to the link for instructions on creating a token.

### Locating settings.yml for Maven

Assuming you have created a Github Token, you must then locate your `settings.xml` file for Maven. The location of this file will depend on your operating system. If you do now know the location of this file you can attempt the following OS-specific commands:

#### Windows Powershell
```bat
mvn -X | Select-String -Pattern "global settings"
```

#### MacOS or Linux Terminal
```sh
mvn -X | grep 'global settings'
```

### Editing settings.xml

Now that you have located settings.xml, you must add the entry for the Towny Github Packages Repository using your key. Your settings.xml file should read something like:
```xml
<settings [...]>
[...]
    <server>
       <id>github-towny</id>
       <username>YOUR-GITHUB-USERNAME</username>
       <password>YOUR-GITHUB-KEY</password>
    </server>
[...]
</settings>
```
Take care to ensure you are formatting your xml file properly. `[...]` represents additional text already present, which you should not edit. Ensure server is an entry directly under settings. Once you have saved the file, you can confirm that you have edited correctly by running:
```sh
mvn help:effective-settings
```

## Cloning & Building Powder

Once in your desired directory, from your terminal, run:

```sh
git clone https://github.com/Kas-tle/Powder
```
Then, navigate to the newly cloned repository:
```sh
cd Powder
```
Finally, build the repository with:
```sh
mvn clean package
```

