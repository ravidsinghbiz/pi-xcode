---
runme:
  document:
    relativePath: SETUP-FLOX-en.md
  session:
    id: 01KSXM5W5XPYJ4D2ZWPGK1W1N5
    updated: 2026-05-30 16:43:12-07:00
---

Check prerequites

```sh
flox --version

# Ran on 2026-05-30 16:42:34-07:00 for 362ms exited with 0
1.***********70
```

Initialize the flox environment

```sh
flox init

# Ran on 2026-05-30 16:42:34-07:00 for 992ms exited with 1
✘ ERROR: Found an existing environment at "/Volumes/ExtremeSSD/TestMacMini/git/pi-xcode/docs/en".

Please initialize a new environment in a different directory.

If you are trying to reinitialize an existing environment,
delete the existing environment using 'flox delete -d "/Volumes/ExtremeSSD/TestMacMini/git/pi-xcode/docs/en"' and try again.
```

Add a local copy of flox/pi.dev

```sh
flox install flox/pi*****.1

# Ran on 2026-05-30 16:42:35-07:00 for 213ms exited with 0
⠁ Installing 1 package(s) to environment 'en'...                                
⠁ Installing 1 package(s) to environment 'en'...                                
⠁ Installing 1 package(s) to environment 'en'... 
⠁ Installing 1 package(s) to environment 'en'...                                
! Package with id 'pi' already installed to environment 'en'
⠁ Installing 1 package(s) to environment 'en'...                                
```

After successful completion, activate the flox environment.