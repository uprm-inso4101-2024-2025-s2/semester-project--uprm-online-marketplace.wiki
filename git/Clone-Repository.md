# Clone the repository to your computer via terminal

You can clone and interact with the repository via two ways:
- HTTPS URL - _username and password will be asked for most interactions_
- SSH URL - _passphrase will be asked for all interactions_

URL for HTTPS:
```
https://github.com/uprm-inso4101-2024-2025-s2/semester-project--uprm-online-marketplace.git
```
URL for SSH: 
```
git@github.com:uprm-inso4101-2024-2025-s2/semester-project--uprm-online-marketplace.git
```


**Clone the repository**. Substitute `URL` with the url from above that applies to how you choose to interact with the repository. A new directory is created. This is the project root.
```
git clone URL
```

You can give a CUSTOM_NAME to your copy of the repository to make it easier to identify the project.
To clone the repository with a CUSTOM_NAME:
```
git clone URL CUSTOM_NAME
```

Example: naming the copy of the repository as 'rumhousing'.
```
git clone URL rumhousing
```

You can even clone the repository multiple times with different CUSTOM_NAMEs if you want. This way you can have a working copy for each branch you need and avoid having to `git switch BRANCH`. Having a working copy for each branch helps avoid accidental pushes to wrong branch.

Example:
```
git clone URL main-branch
git clone URL team-n-branch
git clone URL feature/A-branch
```
