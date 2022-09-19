# Welcome to Simple-CI wiki
You should find a complete documentation on simple-ci. If not, please create an issue.

[[_TOC_]]

## Phylosophy
CI/CD pipelines are powerfull tools for application development but are often tidious to setup and rely on resource-consuming tools like gitlab and jenkins.
Simple-CI aims to be _simple_ by executing CI/CD pipelines directly on the user's development environment.
This allows a quick start of the pipeline setup. Indeed, the user knows it's environment, what packages are available, where his files are located, his network, etc... The pipeline can then be refined to use sandboxed environment like docker and make use of stage dependant variables and ultimately be portable to any machine.

## Installation
See the [installation page](Installation).

## Usage
- `simpleci start`: Create the git hook.
- `simpleci stop`: Delete git hook (The pipeline will not be executed).
- `simpleci init`: Create the git hook and a .simple-ci.yml file.
- `simpleci exec`: Executes the pipeline.
- `simpleci cron [time specification]`: Create a cron job.

More in-depth documentation on commands is available [here](Commands).

## Syntax
- The complete documentation on pipeline syntax is available [here](Pipeline syntax).
- You will also find examples [here](Pipeline examples).

## Contributing
Feel free to submit issues is you want to contribute.