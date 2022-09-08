There is no packaged version yet. The `simpleci` script must be accessible by the hook so you need move it to a folder in your $PATH.
``` bash
# Clone the repo
git clone https://gitlab.com/FrancoisSevestre/simple-ci.git
# Make the script executable as a command
mv simple-ci/simpleci <SomeFolderInYourEnvPath> # Use 'echo $PATH' to find one.
```

### Dependencies
- bash
- git
- [yaml](https://pyyaml.org/wiki/PyYAMLDocumentation) (python module)