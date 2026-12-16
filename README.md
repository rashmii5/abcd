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


