# Dev-dependencies
## Global preferences

### Terminal customisation 
As customisation i added the following lines:
echo -e "\033[36mYoure future is created by what you do \033[33m{\033[39mtoday\033[33m}\033[31m not \033[39mtommorow" `Displays a text as welcome message with multiple colors`
export PS1="\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33;1m\]\w\[\033[m\]\n\"$ " `Displays the root and the current directory and makes sure the next entered command will start on a new line and some fancy colors yay`
export CLICOLOR=1
export LSCOLORS=ExFxBxDxCxegedabagacad
alias ls='ls -GFh'


### Gitlens

#### Why use gitlens?
Gitlens helps to keep track of changes that are committed in the repo.
It's easy to see when certain code snippets are added or changed. Especially when working in teams it can be very useful to see what has changed when proper commit messages are applied.

### One dark pro

#### Why this color-theme
One dark pro helps me to distinct the difference in the various elements used in the code. Therefore it's easier to recognise different pieces of code faster.