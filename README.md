
<properties>
<maven.compiler.source>8</maven.compiler.source>
<maven.compiler.target>8</maven.compiler.target>
<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>

<build>
<plugins>
<plugin>
<groupId>org.codehaus.mojo</groupId>
<artifactId>exec-maven-plugin</artifactId>
<version>3.0.0</version>
<configuration>
<mainClass>com.example.App</mainClass>
</configuration>
</plugin>
</plugins>
</build>





























































# Mv
mvn archetype:generate -DgroupId=com.example -DartifactId=MyApp -DinteractiveMode=false

cd DemoProject

Tree

 nano pom.xml
 
 write below the url tag
<properties>
<maven.compiler.source>8</maven.compiler.source>
<maven.compiler.target>8</maven.compiler.target>
<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>

mvn compile

nono pom.xml

write code been </dependies> AND </PROJECT>
<build>
<plugins>
<plugin>
<groupId>org.codehaus.mojo</groupId>
<artifactId>exec-maven-plugin</artifactId>
<version>3.0.0</version>
<configuration>
<mainClass>com.example.App</mainClass>
</configuration>
</plugin>
</plugins>
</build>

mvn exec:java

mvn package

java -jar target/DemoProject-1.0-SNAPSHOT.jar


// docker

docker --version
sudo apt install docker.io
sudo apt update
sudo systemctl start docker
sudo systemctl enable docker
docker --version

mkdir firstproject

cd firstproject

nano index.html
write some code

nano Dockerfile

FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/


sudo docker build -t image-example .

sudo docker images

sudo docker run -p 8080:80 -d image name
                    8087:80
                    
localhost:8080 or 8087 or http://localhost:8080

sudo docker ps

sudo docker stop CONTAINER_ID

sudo docker rm CONTAINER_ID
