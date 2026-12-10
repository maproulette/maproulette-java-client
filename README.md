# MapRoulette Java Client

![GitHub Action CI Build](https://github.com/maproulette/maproulette-java-client/actions/workflows/pull-request.yml/badge.svg?branch=main)
![Sonatype Nexus (Releases)](https://img.shields.io/nexus/r/org.maproulette.client/maproulette-java-client?server=https%3A%2F%2Foss.sonatype.org)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

The MapRoulette Java Client is a java library that makes it easy to create Projects, Challenges and Tasks. This library focuses primarily on creation, and does not currently implement any other API endpoints.

> [!WARNING]
> This client SDK is no longer maintained, and is not compatible with current versions of the MapRoulette API.

### Contributing

For contributing guidelines see [CONTRIBUTING.md](CONTRIBUTING.md). These guidelines are essential for anyone providing code contributions.

### API

For information on the API Library see the [documentation](docs/using.md).

## Getting Started

Here is examples of adding the library into a project.

<img src="https://search.maven.org/assets/images/gradle.png" width="30" height="30"/> Gradle Groovy DSL:

```
dependencies
{
    implementation "org.maproulette.client:maproulette-java-client:0.4.4"
}
```
