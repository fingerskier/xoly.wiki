#Parser
##xoly.js

`optimize(arr)` => `string`
_this function ?compacts? output_

`parse(str, line, path, evalVars)` => `buffer` => `nil`
- `processQueue(str, buf, evalVars, line, path)` => `nil`
 - `processValue(str, buf, evalVars, line, path)` => `nil`
   - `processQueue(str, buf, evalVars, line, path)` => `nil`
 - `processTag(str, buf, evalVars, line, path)` => `nil`
   - `processExpression(tag, str, buf, evalVars, line, path)` => `string`
   - `processAttributes(tag, str, buf, evalVars, line, path)` => `string`
   - `processBody(tag, str, buf, tag.evalVars, line, path)` => `string`
   - `parse(tag.body, line, path, tag.evalVars)` => `nil`
   - `processQueue(str, buf, tag.evalVars, line, path)` => `nil`
 - `processComment(str, buf, evalVars, line, path)` => `nil`
   - `processQueue(str, buf, evalVars, line, path)` => `nil`
 - `processQueue(str, buf, evalVars, line, path)` => `nil`

`parseFile(path)` => `string`

`renderFile(path, vars, callback)` => `string`
- `render(compiled, vars, callback)` => `string`

`renderString(str, vars)` => `string`
- `render(compiled, vars, callback)` => `string`
