# Business Profile Reviews API Client Library for Java

The Business Profile Reviews API provides access to the reviews of business locations on Google, their review summaries, and the owners' replies to reviews. Projects that have a quota of 0 after enabling the API need to request Business Profile API access at https://developers.google.com/my-business/content/prereqs#request-access. 

This page contains information about getting started with the Business Profile Reviews API
using the Google API Client Library for Java. In addition, you may be interested
in the following documentation:

* Browse the [Javadoc reference for the Business Profile Reviews API][javadoc]
* Read the [Developer's Guide for the Google API Client Library for Java][google-api-client].
* Interact with this API in your browser using the [APIs Explorer for the Business Profile Reviews API][api-explorer]

## Installation

### Maven

Add the following lines to your `pom.xml` file:

```xml
<project>
  <dependencies>
    <dependency>
      <groupId>com.google.apis</groupId>
      <artifactId>google-api-services-businessprofilereviews</artifactId>
      <version>v1alpha-rev20261213-2.9.4</version>
    </dependency>
  </dependencies>
</project>
```

### Gradle

```gradle
repositories {
  mavenCentral()
}
dependencies {
  implementation 'com.google.apis:google-api-services-businessprofilereviews:v1alpha-rev20261213-2.9.4'
}
```

[javadoc]: https://googleapis.dev/java/google-api-services-businessprofilereviews/latest/index.html
[google-api-client]: https://github.com/googleapis/google-api-java-client/
[api-explorer]: https://developers.google.com/apis-explorer/#p/businessprofilereviews/v1/
