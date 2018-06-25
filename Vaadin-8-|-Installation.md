#### 1. Update your pom.xml  

````
<dependency>
   <groupId>com.github.appreciated</groupId>
   <artifactId>app-layout-addon</artifactId>
   <version>0.9.19</version>
</dependency>
````
#### 1.5 [Optional - Only if you are planning to work with the Vaadin Designer (1/2)](https://github.com/appreciated/vaadin-app-layout#working-with-vaadin-designer-1-or-2)

#### 2. Install the dependency by running a Maven goal  

Console
````
mvn clean install
````

#### 4. Compile the theme by running a maven goal / using a IDE Plugin

Console
````
mvn vaadin:compile-theme
````

#### 5. Redeploy/Restart your Vaadin Application if it was running before

#### 6. Clear your browser cache then load your Vaadin Application 