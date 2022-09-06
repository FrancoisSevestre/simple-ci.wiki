# Pipeline examples
## Minimalist example
``` yaml
script:
  - echo "This is as simple as it gets"
```

## Using jobs
``` yaml
jobs:
  - job1
  - job2
 
job1:
  script:
    - echo "This example uses jobs to perform tasks on different environments"
job2:
  variables:
    - difficulty: "simple"
  script:
    - echo "but it's still pretty $difficulty"
```

## Basic example using stages and jobs
``` yaml
variables:
  - GLOBAL_VAR: "Some value"

stages:
  - stage1
  - stage2

stage1:
  variables:
    - MYVAR: "my value"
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
  script:
    - echo "This is the first job."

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