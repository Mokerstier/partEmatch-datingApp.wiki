# Dev-dependencies
## Global preferences

### Terminal customisation 
For my terminal I choose to display: 

* `the Root @ then the name of my laptop,`  
* `| ~/project git Root\~ - [CurrentBranch]`
* `└─> $ <here comes next command>`

The reason i choose this patterns is because i like my new commands to start on a new line and i want to keep track in wich branch i'm currently working when committing to `GIT`
![Terminal](https://github.com/Mokerstier/partEmatch-datingApp/blob/master/repo-assets/local-machine/Screenshot%202019-06-19%20at%2022.39.43.png?raw=true)
_Terminal customisation_
### VSCODE
The reason I use VSCODE is because it comes with allot of useful opensource extensions that are well maintained and when you put some effort in it's real easy to configure. VSCODE also allows me to use the terminal window without changing view as it is a part of the VSCODE interface. The ability to push commits within vscode can really boost your code productivity and workflow. For example you can easily configure color scheme's as shown [below](https://github.com/Mokerstier/partEmatch-datingApp/wiki/6%3A-Local-machine-preferences/_edit#one-dark-pro.). More extensions I use are explained and shown below 

### Gitlens

#### Why use gitlens?
Gitlens helps to keep track of changes that are committed in the repo.
It's easy to see when certain code snippets are added or changed. Especially when working in teams it can be very useful to see what has changed when proper commit messages are applied.

![Gitlens](https://github.com/Mokerstier/partEmatch-datingApp/blob/master/repo-assets/local-machine/Screenshot%202019-06-19%20at%2022.36.15.png?raw=true)
_example of Gitlens_
### One dark pro

#### Why this color-theme
One dark pro helps me to distinct the difference in the various elements used in the code. Therefore it's easier to recognise different pieces of code faster.

![OneDark](https://github.com/Mokerstier/partEmatch-datingApp/blob/master/repo-assets/local-machine/Screenshot%202019-06-19%20at%2022.38.05.png?raw=true)
_example of OneDarkPro_

## Linters Pro's and cons
| Linters: | JShint | Eslint | JSlint |
| --- | --- | --- | --- |
| Pro's:   | API for suspicious code, Supporting for allot of libraries | Configurable, custom rules allowed | Easy to pick up, Old and robust |
| Con's:   | Enforcing vs relaxing | Steep learning curve | No configuration, not maintained |
### Conclusion
Despite the steep learning curve I choose for Eslint because I think its better to configure and a more relevant choice, because from these options its the best maintained and gives more room for personal preferences.

## Eslint for this project is configured like so:
### Eslint dependecies

    "eslint": "^5.16.0",
    "eslint-config-standard": "^12.0.0",
    "eslint-plugin-import": "^2.17.3",
    "eslint-plugin-node": "^9.1.0",
    "eslint-plugin-promise": "^4.1.1",
    "eslint-plugin-standard": "^4.0.0",

### Eslint configs
The following rules are defining style choices for this project

_eslintrc.json_

    "env": {
        "browser": true,
        "es6": true,
        "node": true
    },
    "extends": "standard",
    "globals": {
        "Atomics": "readonly",
        "SharedArrayBuffer": "readonly"
    },
    "parserOptions": {
        "ecmaVersion": 2018,
        "sourceType": "module"
    },
    "rules": {
        "brace-style": ["error", "1tbs", { "allowSingleLine": true }],
        "semi": ["error", "always"],
        "indent": ["error", "tab"],
        "no-tabs": ["error", { "allowIndentationTabs": true }],
        "quotes": ["error", "single"]
    }

There is also added a `.eslintignore` to **exclude** the `node_modules` directory
#### Conclusion
The reason I choose `Eslint` is because its highly configurative compared with other linter options. Its slightly harder to configure compared with Jshint but comes with better support and more people maintaining it. So its expectedly better maintained in the future giving it a more trusty life expectancy on the long run.