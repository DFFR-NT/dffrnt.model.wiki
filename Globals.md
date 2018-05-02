<a name="QModifier"></a>

## `QModifier` : <code>object</code>
Options for `FROM|JOIN` statements

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [DB] | <code>string</code> | <code>&quot;&#x27;&#x27;&quot;</code> | The database of this table; if needed |
| [AS] | <code>string</code> | <code>&quot;&#x27;&#x27;&quot;</code> | The `AS` identifier; if needed |
| [CLS] | <code>string</code> | <code>&quot;&#x27;&#x27;&quot;</code> | The `JOIN` condition; if needed |


* * *

<a name="TFilter"></a>

## `TFilter` : <code>object</code>
An object used to filter a delimited string based on a `RegExp` pattern.

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [split] | <code>string</code> | <code>&quot;\&quot;,\&quot;&quot;</code> | The character(s) the string is delimited with |
| [match] | <code>RegExp</code> | <code>&quot;/.*\/g&quot;</code> | The `RegExp` pattern to filter the strings |
| [equals] | <code>boolean</code> | <code>true</code> | If `false`, returns non-matching strings |
| [join] | <code>string</code> | <code>&quot;\&quot;,\&quot;&quot;</code> | The character(s) the string is rejoined with |


* * *

<a name="TCoalesce"></a>

## `TCoalesce` : <code>object</code>
An array of `coalesce` objects that will trickle down to the matching index of the `converters`

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [none=] | <code>string</code> |  | The string to use if the value is `null` |
| [add=] | <code>string</code> |  | A string to append to the value |
| [insert] | <code>string</code> | <code>&quot;\&quot;%s\&quot;&quot;</code> | A `sprintf` templatethat the value will be placed into |


* * *

<a name="CBConvert"></a>

## `CBConvert` : <code>function</code>
A `callback` to handle an custom transformations for each filter.

**Kind**: global typedef

* * *