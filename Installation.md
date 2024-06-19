To include the GithubAPI library in your project, follow the instructions for your specific build tool:

## Maven
Add the following dependency to your pom.xml:

```xml
<dependency>
    <groupId>io.github.coho04</groupId>
    <artifactId>githubapi</artifactId>
    <version>1.0.5</version>
</dependency>
```

## Gradle (Groovy DSL)
Add the following to your build.gradle:
```
implementation group: 'io.github.coho04', name: 'githubapi', version: '1.0.5'
```
Or alternatively:
```
implementation 'io.github.coho04:githubapi:1.0.5'
```

## Gradle (Kotlin DSL)
Add the following to your build.gradle.kts:

```
implementation("io.github.coho04:githubapi:1.0.5")
```

## SBT
Add the following to your build.sbt:

```
libraryDependencies += "io.github.coho04" % "githubapi" % "1.0.5"
```

## Ivy
Add the following dependency to your ivy.xml:
```
<dependency org="io.github.coho04" name="githubapi" rev="1.0.5"/>
```

## Grape
Add the following annotation to your Groovy script:
```
@Grapes(
    @Grab(group='io.github.coho04', module='githubapi', version='1.0.5')
)
```

## Leiningen
Add the following to your project.clj:
```
[io.github.coho04/githubapi "1.0.5"]
```

## Apache Buildr
Add the following to your buildfile:
```
'io.github.coho04:githubapi:jar:1.0.5'
```

These snippets will ensure the GithubAPI library is correctly included in your project, allowing you to leverage its functionalities.
