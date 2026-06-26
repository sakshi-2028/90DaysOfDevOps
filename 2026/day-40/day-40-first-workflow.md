Day 40 - My First GitHub Actions Workflow
Objective

Learn how to create and run a basic GitHub Actions workflow that executes automatically whenever code is pushed to the repository.



Workflow yml

name: hello

"on": 
  push:

jobs:
  greet:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: print hello
        run: echo "Hello from GitHub Actions!"

      - name: print the current branch
        run: | 
          echo "current branch: ${{ github.ref_name }}"


          <img width="1920" height="1080" alt="Screenshot 2026-06-25 at 1 13 04 PM" src="https://github.com/user-attachments/assets/55754dd7-4fca-4eec-a244-ed0d44755e72" />

Understanding the Workflow
on:

The on: key specifies when the workflow should run. It defines the event that triggers the workflow.

Example:

on:
  push:

This means the workflow starts automatically every time code is pushed to the repository.

jobs:

The jobs: section contains one or more jobs that GitHub Actions executes. Each job runs in its own virtual machine (runner).

Example:

jobs:
  greet:

Here, greet is the name of the job.

steps:

The steps: section lists the tasks that are executed one after another inside a job.

Example:

steps:
  - uses: actions/checkout@v4
  - run: echo "Hello"

Each step performs one action, such as checking out the repository, installing dependencies, or running commands.

What I Learned
GitHub Actions automates development tasks.
A workflow is defined using a YAML file.
The on: key determines when the workflow starts.
The jobs: key groups related tasks.
The steps: key defines the sequence of commands or actions.
Each push to the repository automatically triggers the workflow.
A successful workflow is displayed with a green check mark in the Actions tab.
Outcome

Successfully created and executed my first GitHub Actions workflow. Verified that it ran successfully after pushing the code and understood the purpose of the on:, jobs:, and steps: sections.
