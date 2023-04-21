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
      implementation 'ru.xezard:XGlowAPI:{latest_version}'
  }
- Maven:
  ```
  <dependency>
      <groupId>ru.xezard</groupId>
      <artifactId>XGlowAPI</artifactId>
      <version>{latest_version}</version>
  </dependency>