To get started with GithubAPI, follow these steps to interact with GitHub repositories:

1. Initialize GithubAPI:

```java
Github github = new Github("your_access_token");
```

2. Get Repository by Organisation:

```java
GHOrganisation organisation = github.findOrganisationByName("organisation_name");
GHRepository repository = organisation.findRepositoryByName("repo_name");
System.out.println("Repository name: " + repository.getName());
```

3. Get Repository by User:

```java
GHUser user = github.findUserByName("username");
GHRepository userRepository = user.findRepositoryByName("repo_name");
System.out.println("Repository name: " + userRepository.getName());
```

4. Get Repositories by SelfUser:

```java
GHUser selfUser = github.getSelfUser();
GHRepository selfUserRepository = selfUser.findRepositoryByName("repo_name");
System.out.println("Repository name: " + selfUserRepository.getName());
```

These examples demonstrate how to authenticate, and retrieve repositories by organization, user, and the authenticated user. Make sure to replace `"your_access_token"`, `"organisation_name"`, `"username"`, and `"repo_name"` with actual values.