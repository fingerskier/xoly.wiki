#xoly
##overview

This core code was gleaned from [Lafougere](https://github.com/Lafougere/node-cfml)


###**The High Level**
`xoly.parse(str, line, path, evalVars)`

`xoly.parseFile(path)`

`xoly.renderFile(path, vars, callback)`

`xoly.renderString(str, vars)`

`vars` is an object passed into the renderer for state storage

`callback` is not used (TODO?)


###**[Adding custom tags](Custom Tags)**