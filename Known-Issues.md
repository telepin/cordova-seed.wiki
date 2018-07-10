### Bootstrap setup
There is currently an issue with injecting bootstrap with version > 4.0.0-beta.2.
The workaround to this is to go into bootstraps _package.json_ (node_modules/bootstrap/package.json) and remove lines 31 and 32
```
"browserslist": [
"last 1 major version", <----- delete this line
">= 1%", <----- delete this line
"Chrome >= 45",
"Firefox >= 38",
"Edge >= 12",
"Explorer >= 10",
"iOS >= 9",
"Safari >= 9",
"Android >= 4.4",
"Opera >= 30"
]
```