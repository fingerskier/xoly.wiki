#Custom Tags

##Location
Each custom tag is added to the tags object in `xoly.js` (line 6+).

The require name must match the actual name within the text input:
  i.e. `<xloop ...>...</xloop>` must have a corresponding `tags.xloop` property

The required file doesn't have to match at this time - but it will later (issue #1).


##Handler
A custom-tag handler may export an object similar to this:
```
{
  afterBegin(tag, str, buf) {
    buf.push(tag)
  }
  ,
  afterBody(tag, str, buf, parse) {
    buf.push(tag)
  }
  ,
  afterEnd(tag, str, buf, parseFile) {
    buf.push(tag)
  }
  ,
  hasBody: BOOL  // controls whether the tag's innards are processed _or not_
  ,
  render(tag, vars, renderFn) {
    return STRING
  }
  ,
  tagMatch: REGEX  // identifies the closing tag
}
```

##Parameters
```
tag = {
  attributes: {}
}
```
The `tag` object contains the state of this tag.
You're free to populate it as you see fit but those properties listed above will be handled by the engine

`str`

`buf`
A stream of renderer stuff.  This is munged together into the final output

`vars`
State shared by this tag and it's children.
