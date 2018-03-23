Scripts are formatted in `json` format, as the follows:

```js
{
    "objectID": {
        "type": "linear",
        "effect": "none",
        "dialog": [
            "SELF:Text Text Text",
            "SELF:Txt txt txt"
        ]
    }
}
```

Where:

Name     | Description | Type
---------|-------------|--------
`objectID` | Name of object as it appears in Unity | `string`
`type` | Type of dialog | `linear` or `binary`
`effect` | Effects of dialog - either no effect, or progresses story | `none` or `<scene>` where `<scene>` is the name of the next scene
`dialog` | An array of `line`s that are scrolled manually by the user | `[string]`

## Dialog

The dialog has the format as follows:

```
<FROM>:<TEXT>
```

Where `<FROM>` is the speaker and `<TEXT>` is the line of dialog that the speaker says.