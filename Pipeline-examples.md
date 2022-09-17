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
    difficulty: "simple"
  script:
    - echo "but it's still pretty $difficulty"
```

## Basic example using stages and jobs
```yaml
variables:
  GLOBAL_VAR: "last"

stages:
  - stage1
  - stage2

stage1:
  variables:
    MYVAR: "second"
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
    - echo "This is the $MYVAR job."

job3:
    script:
    - echo "This is the $GLOBAL_VAR job, that will be executed after stage1 is completed."
```

## Minimalist example with artifacts and variables
``` yaml
variables:
  file_name: "super"
artifacts:
  paths:
    - super
script:
  - echo "this message will be saved in artifacts" > $file_name
```
