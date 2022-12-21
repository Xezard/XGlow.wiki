To get a XGlow into your build:  
First include jitpack repository: 
- Gradle:  
  ```
  repositories {
      maven { url 'https://jitpack.io' }
  }
- Maven:
  ```
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
And then add XGlow to the dependency:
- Gradle: 
  ```
  dependencies {
      implementation 'com.github.Xezard.XGlow:XGlow:{latest_version}'
  }
- Maven:
  ```
  <dependency>
      <groupId>com.github.Xezard.XGlow</groupId>
      <artifactId>XGlow</artifactId>
      <version>{latest_version}</version>
  </dependency>