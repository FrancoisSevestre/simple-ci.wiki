# Welcome to Simple-CI wiki
You should find a complete documentation on simple-ci here.

## Why simple-CI?
Automation pipelines like GitLab CI/CD are great tools for improving software development.
However, the syntax can be tidious and the user relies completely on gitlab and it's runners (even though you can create your own runners).
Furthermore, installing tools like gitlab and jenkins locally consumes a lot of resources and requires having them running in the background.

Simple-CI solves these issues by providing a dead-simple way for the user to run a CI/CD pipeline:
  1. Start simple-ci in your repository
  2. Build your pipeline in the .simple-ci.yml file
  3. Commit a change with git and let the pipeline execute
  4. Profit

## Installation and dependencies
### Dependencies:
- bash
- git
- yq

### Installation:

## Usage
- `simple-ci start`: Create the git hook.
- `simple-ci stop`: Delete git hook (The pipeline will not be executed).
- `simple-ci exemple`: Create a basic example of .simple-ci.yml file (if it doesn't exists).
- `simple-ci init`: Create the git hook and the .simple-ci.yml file (start + example).
- `simple-ci exec`: Executes the pipeline.
- `simple-ci cron [time specification]`: Create a cron job.

More in-depth documentation on commands is available [here](Commands).

## Syntax
- The complete documentation on pipeline syntax is available [here](Pipeline syntax).
- You will also find examples [here](Pipeline examples).

## Contributing
Feel free to submit issues is you want to contribute.