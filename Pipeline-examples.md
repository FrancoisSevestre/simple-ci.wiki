# Pipeline exemples
## Basic exemple using stages and jobs
``` yaml
# Two level task organisation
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