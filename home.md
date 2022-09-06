# Simple-CI
## Why simple-CI?
Automation pipelines like GitLab CI/CD are great tools for improving software development.
However, the syntax can be tidious and the user relies completely on gitlab and it's runners (even though you can create your own runners).
Furthermore, installing tools like gitlab and jenkins locally consumes a lot of resources and requires having them running in the background.

Simple-CI solves these issues by providing a dead-simple way for the user to run a CI/CD pipeline.

## Usage
- `simple-ci start`: Create the git hook.
- `simple-ci stop`: Delete git hook (The pipeline will not be executed).
- `simple-ci exemple`: Create a basic example of .simple-ci.yml file (if it doesn't exists).
- `simple-ci init`: Create the git hook and the .simple-ci.yml file (start + example).
- `simple-ci exec`: Executes the pipeline.
- `simple-ci cron [time specification]`: Create a cron job.

## Syntax