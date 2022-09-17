## Global organisation of tasks

```json
gobal {
  stage {
    job {
      actions
    }
  }
}
```

## Parsing process

```
-> Stages?
   |- yes -> run stages according to the order, run jobs inside stages concomitantly.
   |- no  -> Jobs?
             |- yes -> run jobs according to order
             |- no  -> run script.
```

## Keywords

Keywords are used to describe environment and actions performed by the pipeline.

### **_stages_** \[global only\]

- Declare stages of the pipeline.
- The stages will be executed according to the given list order.
- There is no default stages

#### Syntax

```yaml
stages:
  - stage1
  - stage2
```

### **_jobs_** \[stage only\]

- Declare the jobs of the stage.
- If stages are declared, jobs must be declared by referring to the corresponding stage (see syntax).
- If no stages are declared, jobs will be executed according to the given list order.
- There is no default jobs.

#### Syntax

```yaml
stage1:
  jobs:
    - job1
    - job2
```

### **_script_** \[global, job\]

- List the commands to be executed.
- Can be used at the global if no stages or jobs declared, must be used inside a job otherwise.
- Note: commands will be executed with _bash_ in local and with _sh_ inside docker.

#### Syntax

```yaml
job1:
  - script:
      - echo "hello"
      - echo "world"
```

### **_variables_** \[global, stage, job\]

- Declare custom variables.
- Variables can be declared at each levels.
- Local variables overwrite the global ones locally.

#### Syntax

```yaml
variables:
  Key: "Value"
  Key2: "Value2"
```

### **_inside_docker_** \[global, stage, job\]

- Perform actions inside a docker image.
- The repository is cloned inside the docker image at the given path.
- Note: commands from script will be executed with _sh_ inside docker.

#### Syntax

```yaml
inside_docker:
  image: nginx:latest
  path: /
```

### **_artifacts_** \[global (only if not jobs are defined), job\]

- Save files from the temporary directory created during the script execution.
- The files listed will be placed in the artifacts folder next to the git folder (git folder name + "-artifacts")

#### Syntax

```yaml
artifacts:
  paths:
    - compiled_binary
    - logs/compilation.log
```

## Script exemple

This example and others are available [here](Pipeline%20examples).

```yaml
# Two level task organisation
variables:
  GLOBAL_VAR: "Some value"

stages:
  - stage1
  - stage2

stage1:
  variables:
    MYVAR: "my value"
  jobs:
    - job1
    - job2

stage2:
  inside_docker:
    image: ruby:2.7
    path: /tmp/
  jobs:
    - job3

job1:
  artifacts:
    paths:
      - new_file
  script:
    - echo "This is the first job."
    - touch new_file

job2:
  inside_docker:
    image: ruby:2.7
    path: /tmp/
  script:
    - echo "This is the second job."

job3:
    script:
    - echo "This is the third job, that executes after stage1 if finished."
```