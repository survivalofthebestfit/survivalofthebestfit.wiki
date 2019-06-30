# Dealing with push/pull of `/dist`

All of our compiled files are added to `/dist` so we can just deploy this folder on the `gh-pages` branch. While developing, the easiest to avoid merge conflict with this directory would be:

`git add -- . :!dist/*`

Another way to deal with this is to add a branch specific .gitignore files (we can't add /dist to the master as it is required for gh-pages branch)

https://gist.github.com/wizioo/c89847c7894ede628071