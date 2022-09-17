# `simpleci init`
For a quick start. Use it when located anywhere in the git repository. This command will create a git hook in .git/hooks/post-commit and a example pipeline at .simple-ci.yml

# `simpleci start`
This command will (re)create the git hook. Use it to allow pipeline execution after a commit. Not necessary if you used `simpleci init`

# `simpleci stop`
This command will delete the git hook and avoid pipeline execution after a commit. Use `simpleci start` to re-enable it.

# `simpleci exec`
This command will execute the pipeline without waiting for a commit.
Options:
- `--file|-f [path/to/file]`: Use the given file instead of .simple-ci.yml

# `simpleci clean`
This command will delete the artifacts directory and it's sub-directories.

# `simpleci cron [time specification]`
This command will create a cron job for the execution of the pipeline following the time specification formatted for cron.

For instance: `simpleci cron "* * * * *"` will enable execution of the pipeline every minutes.