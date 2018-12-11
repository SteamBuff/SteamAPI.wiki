```
uploadArchives {
    repositories {
        mavenDeployer {
            repository(url: "https://oss.sonatype.org/content/repositories/releases/") {
                authentication(userName: ossrhUsername, password:ossrhPassword)
            }
            pom.version = "0.6-beta"
            pom.artifactId = "SteamAPI"
            pom.groupId = "org.steambuff"
        }
    }
}
```