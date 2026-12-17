Continuous Integration Pipeline Automation Using Jenkins


Step 3 – Create a Python project
1. Open Visual Studio Code.
2. Click File → Open Folder.
3. Create a new folder named: Jenkins-Experiment
4. Open that folder in VS Code.
5. Create a new file named:
app.py
paste -
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    return a / b

create test_app.py

import unittest
from app import add, subtract, multiply, divide

class TestCalculator(unittest.TestCase):

    def test_add(self):
        self.assertEqual(add(5, 3), 8)

    def test_subtract(self):
        self.assertEqual(subtract(5, 3), 2)

    def test_multiply(self):
        self.assertEqual(multiply(5, 3), 15)

    def test_divide(self):
        self.assertEqual(divide(6, 3), 2)

if __name__ == "__main__":
    unittest.main()

Step 5 – Create a GitHub repository
1. Open GitHub – New Repository.
2. Repository name:Jenkins-Experiment

in vs code
new terminal
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/rashmii5/Jenkins-Experiment.git
git push -u origin main

Step 1: Create a new Jenkins job
1. Open Jenkins: http://localhost:8080
2. On the dashboard, click New Item.
3. Enter the name: Calculator-Pipeline
4. Select Pipeline.
5. Click OK.

next configure
Step 2: Add the pipeline script
1. Scroll down to the Pipeline section.
2. Under Definition, select Pipeline script.
3. In the Script box, paste this code:
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/rashmii5/Jenkins-Experiment.git'
            }
        }

        stage('Test') {
            steps {
                bat 'python -m unittest'
            }
        }
    }
}
4. Click Save.

cmd - where python
Step 2: Update the Jenkins pipeline
1. Open Jenkins → Calculator-Pipeline.
2. Click Configure.
3. Scroll to the Pipeline Script.
4. Find this line:
bat 'python -m unittest'
in this replace python with actualy python path with ""

open - https://pinggy.io
1. On the Pinggy website, find the Start a Tunnel or Quick Start section.
2. Enter local port 8080 if asked.
3. Copy the SSH command provided by Pinggy.
ssh -p 443 -R0:127.0.0.1:8080 free.pinggy.io
If it asks:

Are you sure you want to continue connecting?

Type yes and press Enter.

If it asks for a password, just press Enter.
copy the link
Jenkins will open

Step 6: Configure Jenkins trigger
1. Open Jenkins dashboard.
2. Click Calculator-Pipeline.
3. Click Configure.
4. Scroll to Build Triggers.
5. Tick GitHub hook trigger for GITScm polling.

Step 7: Create GitHub Webhook
1. Open your GitHub repository: Jenkins-Experiment.
2. Click Settings → Webhooks.
3. Click Add webhook.
Fill in:
Field	Value
Payload URL	https://ouhie-122-171-18-166.free.pinggy.net/github-webhook/
Content type	application/json
Secret	Leave blank
SSL verification	Enable
Events	Send me everything
4. Click Add webhook.
6. Click Apply, then Save.

Step 8: Test the webhook
1. Open your project folder in VS Code.
2. Open app.py.
3. Make a small change, for example add this comment at the bottom:

git add .
git commit -m "Test GitHub webhook"
git push origin main

<h2>selenium</h2>
Step 1: Open Eclipse and create a Maven project
1. Open Eclipse IDE.
2. Click File.
3. Select New → Maven Project.
4. Click Next.
5. If you see the option Create a simple project (skip archetype selection), leave it unchecked.
6. Click Next.
You should now see the Archetype selection screen.
Step 2: Select Maven Archetype
In the search/filter box, type:

maven-archetype-quickstart

Select:

org.apache.maven.archetypes : maven-archetype-quickstart

Click Next.

This creates a basic Java Maven project structure for us.
Step 3: Enter project details
Enter the following:
Field	Value
Group Id	com.selenium
Artifact Id	SeleniumTest
Version	Leave default
Package	com.selenium
Click Finish.

Step 5: Add Selenium dependency
Now we need to add Selenium to our Maven project.
1. Expand your project in Eclipse.
2. Find pom.xml.
3. Double-click it.
4. Open the pom.xml tab (not Overview).
You will see XML code.

Find the dependencies section. If it doesn't exist, add it before the closing </project> tag.

Add this dependency:

<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-java</artifactId>
    <version>4.27.0</version>
</dependency>

Step 6: Create the Java class
According to your notes:
1. Expand src/test/java.
2. Right-click it.
3. Select New → Class.
4. Enter the class name:
Info

5. Click Finish.


package com.selenium.SeleniumTest;


import java.time.Duration;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.openqa.selenium.support.ui.ExpectedConditions;

public class Info {

    public static void main(String[] args) throws Exception {

        String username = "871393115623";
        String password = "Rashmi0556";

        String expectedTitle = "IONERP";

        WebDriver driver = new ChromeDriver();

        try {
            driver.manage().window().maximize();

            driver.get("http://vvce.ion-education.in/login");

            WebDriverWait wait =
                new WebDriverWait(driver, Duration.ofSeconds(10));

            wait.until(ExpectedConditions.visibilityOfElementLocated(
                By.id("username")
            )).sendKeys(username);

            driver.findElement(By.id("password"))
                  .sendKeys(password);

            driver.findElement(By.xpath(
                "//button[@type='submit' and normalize-space()='Sign In']"
            )).click();

            Thread.sleep(3000);

            String actualTitle = driver.getTitle();

            boolean isPass =
                expectedTitle.equals(actualTitle);

            System.out.println(
                "Result: " + (isPass ? "PASS" : "FAIL")
            );

            System.out.println("Actual Title: " + actualTitle);

            if (!isPass) {
                throw new AssertionError(
                    "Expected: " + expectedTitle +
                    ", Actual: " + actualTitle
                );
            }

        } finally {
            driver.quit();
        }
    }
}

<h2>docker image:</h2>

Step 1: Create a local Docker registry
CMD – Windows
First, make sure Docker Desktop is running.

Open Command Prompt (CMD) and execute:
docker run -d -p 5000:5000 --restart=always --name local-registry registry:2
docker ps
docker build -t localhost:5000/student-demo-app:6 .
docker tag localhost:5000/student-demo-app:6 localhost:5000/student-demo-app:latest
docker push localhost:5000/student-demo-app:6
docker push localhost:5000/student-demo-app:latest

Now verify:
docker ps
You should see a container named local-registry with port 5000.

Step 2: Create a GitHub repository
1. Open GitHub.
2. Click New repository.
3. Repository name: docker-pipeline
4. Set visibility to Public.
5. Don't add README or any other files.
6. Click Create repository.
Now create two files inside your repository.

File 1: app.py
from flask import Flaskimport osapp = Flask(__name__)@app.route("/")def hello():    version = os.getenv("APP_VERSION", "v1.0")    return f"<h1>Hello Students! Running container build: {version}</h1>"if __name__ == "__main__":    app.run(host="0.0.0.0", port=5000)
File 2: Dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
Commit both files to the main branch.

dockerfile:
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]

open: http://localhost:8080
create jenkinsfile
paste this:

pipeline {
    agent any

    environment {
        REGISTRY = 'localhost:5000'
        IMAGE_NAME = 'student-demo-app'
        PYTHON = 'C:\\Users\\nayak\\AppData\\Local\\Programs\\Python\\Python314\\python.exe'
        DOCKER = 'C:\\Users\\nayak\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Application Build & Test') {
            steps {
                echo 'Verifying Python syntax...'
                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'
                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('Push Image to Registry') {
            steps {
                echo 'Pushing versioned image...'
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
    }
}
(in environment change the paths of python and docker to their actual path in the system) - where python and where docker in "cmd"

Step 4: Create a Jenkins Pipeline Job
Jenkins
1. Open Jenkins

Go to:

http://localhost:8080

2. Create a new job
1. Click New Item.
2. Enter item name: Docker-Image-Pipeline
3. Select Pipeline.
4. Click OK.
3. Configure the pipeline

Scroll down to the Pipeline section.

Set these options:
Setting	Value
Definition-	Pipeline script from SCM
SCM-	Git
Repository URL-	Your GitHub repository URL
Branch Specifier-	*/main
Script Path-	Jenkinsfile
For Repository URL, paste your GitHub URL
4. Save

Step 5: Run the Jenkins Pipeline
1. Open Jenkins dashboard.
2. Click Docker-Image-Pipeline.
3. On the left side, click Build Now
Step 14: Run the pipeline

tep 15: Verify Docker images
Now open Windows CMD and execute:

1. Check generated images
docker images
curl http://localhost:5000/v2/_catalog
curl http://localhost:5000/v2/student-demo-app/tags/list

<h2>restapi</h2>

Open Docker Desktop

Open VS Code or PowerShell.
Step 1: Create the project folder
Open CMD and execute:
mkdir lab-json
cd lab-json
Step 2: Create the application file
Execute:
notepad server.js


const express = require("express");

const app = express();
app.use(express.json());

let posts = [
    {
        id: 1,
        title: "Welcome",
        body: "Seed record created when container starts",
        userId: 1
    }
];

app.get("/posts", (req, res) => {
    res.json(posts);
});

app.post("/posts", (req, res) => {
    const post = {
        id: posts.length ? Math.max(...posts.map(p => p.id)) + 1 : 1,
        ...req.body
    };

    posts.push(post);
    res.status(201).json(post);
});

app.get("/posts/:id", (req, res) => {
    const post = posts.find(p => p.id == req.params.id);

    if (!post) return res.status(404).json({ message: "Post not found" });

    res.json(post);
});

app.put("/posts/:id", (req, res) => {
    const index = posts.findIndex(p => p.id == req.params.id);

    if (index === -1) {
        return res.status(404).json({ message: "Post not found" });
    }

    posts[index] = { ...posts[index], ...req.body };
    res.json(posts[index]);
});

app.delete("/posts/:id", (req, res) => {
    const index = posts.findIndex(p => p.id == req.params.id);

    if (index === -1) {
        return res.status(404).json({ message: "Post not found" });
    }

    posts.splice(index, 1);
    res.status(200).json({ message: "Post deleted successfully" });
});

app.listen(3000, "0.0.0.0", () => {
    console.log("REST API running on port 3000");
});

Step 3: Create the Dockerfile
notepad Dockerfile

FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY server.js .

EXPOSE 3000

CMD ["node", "server.js"]

Step 4: Create package.json

{
  "name": "lab-json",
  "version": "1.0.0",
  "description": "REST API experiment",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "4.21.2"
  }
}
Step 5: Build your own Docker image
In CMD, make sure you're inside the lab-json folder.

Run:
docker build -t lab-json:1.0 .

if it shows error:
dir
ren Dockerfile.txt Dockerfile
docker build -t lab-json:1.0 .
docker images

Step 6: Create the container
First, run:
docker rm -f devops-api
docker run -d --name devops-api -p 4000:3000 lab-json:1.0
docker ps

Step 9: Open Postman
1. Open Postman.
2. Click New → HTTP Request.
3. You'll see a request method dropdown (GET by default), URL field and Send button.
Our base URL is:
http://localhost:4000/posts

Step 10: Perform GET request
GET – Retrieve data
1. Select GET from the method dropdown.
2. Enter:
http://localhost:4000/posts
3. Click Send.

Expected response:
[
  {
    "id": 1,
    "title": "Welcome",
    "body": "Seed record created when container starts",
    "userId": 1
  }
]

Step 11: Perform POST request
POST – Create data
1. Change method to POST.
2. Keep the same URL:
http://localhost:4000/posts


3. Click Body.
4. Select raw.
5. Change the format dropdown to JSON.
6. Paste:
{
  "title": "DevOps Experiment",
  "body": "Learning REST API using Postman and Docker",
  "userId": 2
}


7. Click Send.

Expected response:
{
  "id": 2,
  "title": "DevOps Experiment",
  "body": "Learning REST API using Postman and Docker",
  "userId": 2
}

Step 12: Validate your POST response
In Postman, open the Scripts → Post-response tab and paste:

pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Response contains title", function () {
    let jsonData = pm.response.json();
    pm.expect(jsonData.title).to.eql("DevOps Experiment");
});

Step 13: PUT request – Update a post
1. In Postman, change the method to PUT.
2. Enter this URL:
http://localhost:4000/posts/2


3. Go to Body → raw → JSON.
4. Enter:
{
  "title": "Updated DevOps Experiment",
  "body": "Updated using PUT request in Postman",
  "userId": 2
}


5. Click Send.
Expected: 200 OK
Expected response:
{
  "id": 2,
  "title": "Updated DevOps Experiment",
  "body": "Updated using PUT request in Postman",
  "userId": 2
}

Validate the PUT response
Go to Scripts → Post-response and enter:
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Post title is updated", function () {
    let data = pm.response.json();
    pm.expect(data.title).to.eql("Updated DevOps Experiment");
});

Step 14: DELETE request – Delete a post
1. Change the method to DELETE.
2. Enter:
http://localhost:4000/posts/2
3. Click Send.
Expected: 200 OK
Expected response:
{
  "message": "Post deleted successfully"
}

Validate the DELETE response

Go to Scripts → Post-response and paste:

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Delete confirmation received", function () {
    let data = pm.response.json();
    pm.expect(data.message).to.eql("Post deleted successfully");

});


Step 15: Verify deletion using GET
Change the method to GET and enter:
http://localhost:4000/posts
Click Send.

You should now see only the original post with ID 1.







