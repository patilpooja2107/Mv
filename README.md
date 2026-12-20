
<!DOCTYPE html>
<html>
<head>
    <title>Student Registration</title>

    <style>
        body {
            font-family: Arial;
            background-color: lightblue;
        }

        .form {
            background-color: white;
            width: 300px;
            padding: 20px;
            margin: 50px auto;
            border-radius: 10px;
        }

        h2 {
            text-align: center;
            color: blue;
        }

        input {
            width: 100%;
            padding: 8px;
            margin: 8px 0;
            box-sizing: border-box;
        }

        button {
            background-color: blue;
            color: white;
            padding: 10px;
            width: 100%;
            border: none;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <div class="form">

        <h2>Registration Form</h2>

        <form>
            <input type="text" placeholder="Enter Name">

            <input type="email" placeholder="Enter Email">

            <input type="password" placeholder="Enter Password">

            <input type="text" placeholder="Enter Mobile Number">

            <button type="submit">Register</button>
        </form>

    </div>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <title>Student Registration</title>

    <style>
        body {
            font-family: Arial;
            background-color: lightblue;
        }

        .form {
            background-color: white;
            width: 300px;
            padding: 20px;
            margin: 50px auto;
            border-radius: 10px;
        }

        h2 {
            text-align: center;
            color: blue;
        }

        input {
            width: 100%;
            padding: 8px;
            margin: 8px 0;
            box-sizing: border-box;
        }

        button {
            background-color: blue;
            color: white;
            padding: 10px;
            width: 100%;
            border: none;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <div class="form">

        <h2>Registration Form</h2>

        <form>
            <input type="text" placeholder="Enter Name">

            <input type="email" placeholder="Enter Email">

            <input type="password" placeholder="Enter Password">

            <input type="text" placeholder="Enter Mobile Number">

            <button type="submit">Register</button>
        </form>

    </div>

</body>
</html>





























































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
</build

java -jar target/DemoProject-1.0-SNAPSHOT.jar


FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/



sudo docker rm CONTAINER_ID
