# Get a full list of the distribution names
- `wsl -l -v ` <p>
example:
```
C:\Users\USER_NAME> wsl -l -v
  NAME            STATE           VERSION
* Ubuntu-20.04    Stopped         2
```

# Export
- `wsl --export DISTRIBUTION_NAME DIRECTORY\DISTRIBUTION_NAME.tar` <p>
example: `wsl --export Ubuntu-20.04 C:\Users\USER_NAME\Documents\Ubuntu-20.04.tar`

# Import
- `wsl --import DISTRIBUTION_NAME C:\Users\USER_NAME\AppData\Local\Packages\DISTRIBUTION_NAME DIRECTORY\DISTRIBUTION_NAME.tar` <p>
example: `wsl --import Ubuntu-20.04 C:\Users\USER_NAME\AppData\Local\Packages\Ubuntu-20.04 C:\Users\USER_NAME\Documents\Ubuntu-20.04.tar`

# Remove
- `wsl --unregister Ubuntu-20.04`