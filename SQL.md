
* * *

<a name="SQL"></a>

## SQL
**Kind**: global class

* [SQL](#SQL)
    * [`new SQL()`](#new_SQL_new)
    * [`.QRY([instatiate])`](#SQL.QRY) ⇒ [<code>QRY</code>](#QRY)
    * [`.SLC([...columns])`](#SQL.SLC) ⇒ [<code>QRY</code>](#QRY)
    * [`.INS(table, ...columns)`](#SQL.INS) ⇒ [<code>QRY</code>](#QRY)
    * [`.UPD(table, ...options)`](#SQL.UPD) ⇒ [<code>QRY</code>](#QRY)
    * [`.DEL()`](#SQL.DEL) ⇒ [<code>QRY</code>](#QRY)
    * [`.PLACEHOLD(key)`](#SQL.PLACEHOLD) ⇒ <code>RegExp</code>
    * [`.FORMAT(query, values)`](#SQL.FORMAT) ⇒ <code>string</code>
    * [`.CLAUSE(column, operator, condition, prefix)`](#SQL.CLAUSE) ⇒ <code>string</code>
    * [`.TYPE(field, next)`](#SQL.TYPE) ⇒ <code>mysql.parser</code>
    * [`.PAGE(vals, threshold)`](#SQL.PAGE) ⇒ <code>Object</code>
    * [`.JOIN(vals, [filter], [coalesce], [convert])`](#SQL.JOIN) ⇒ <code>string</code>
    * [`.LIST(vals, [filters], [coalesces], [converters])`](#SQL.LIST) ⇒ <code>Array.&lt;string&gt;</code>
    * [`.BRKT(val, brackets, join)`](#SQL.BRKT) ⇒ <code>string</code>
    * [`.COALESCE()`](#SQL.COALESCE) ⇒ <code>string</code>
    * [`.CONCAT(...args)`](#SQL.CONCAT) ⇒ <code>string</code>
    * [`.CONCAT_WS(separator, ...args)`](#SQL.CONCAT_WS) ⇒ <code>string</code>
    * [`.SOCKET([options])`](#SQL.SOCKET) ⇒ <code>string</code>
    * [`.LIMIT(lmt)`](#SQL.LIMIT) ⇒ <code>string</code>
    * [`.OFFSET(ofs)`](#SQL.OFFSET) ⇒ <code>string</code>


* * *

<a name="new_SQL_new"></a>

### `new SQL()`
A collection of SQL Utilities


* * *

<a name="SQL.QRY"></a>

### `SQL.QRY([instatiate])` ⇒ [<code>QRY</code>](#QRY)
Instantiates a new `QRY` object, unless otherwise specified

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: [<code>QRY</code>](#QRY) - An instatiated `QRY` object, unless otherwise specified

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [instatiate] | <code>boolean</code> | <code>true</code> | if `false`, does NOT instatiate the `QRY` |


* * *

<a name="SQL.SLC"></a>

### `SQL.SLC([...columns])` ⇒ [<code>QRY</code>](#QRY)
Begin a `SELECT` statement

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: [<code>QRY</code>](#QRY) - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| [...columns] | <code>string</code> \| <code>Object.&lt;string, string&gt;</code> | The columns to`SELECT` |


* * *

<a name="SQL.INS"></a>

### `SQL.INS(table, ...columns)` ⇒ [<code>QRY</code>](#QRY)
Begin a `INSERT` statement

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: [<code>QRY</code>](#QRY) - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| table | <code>string</code> | The table recieving `INSERTS` |
| ...columns | <code>string</code> | The columns recieving `VALUES` |


* * *

<a name="SQL.UPD"></a>

### `SQL.UPD(table, ...options)` ⇒ [<code>QRY</code>](#QRY)
Begin a `UPDATE` statement

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: [<code>QRY</code>](#QRY) - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| table | <code>string</code> | The table recieving `UPDATES` |
| ...options | <code>string</code> | An optional `identifer` and `database` for the table |


* * *

<a name="SQL.DEL"></a>

### `SQL.DEL()` ⇒ [<code>QRY</code>](#QRY)
Begin a `DELETE` statement

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: [<code>QRY</code>](#QRY) - The `QRY` instance chain

* * *

<a name="SQL.PLACEHOLD"></a>

### `SQL.PLACEHOLD(key)` ⇒ <code>RegExp</code>
Creates a `regex` pattern to match a query-template placeholder

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>RegExp</code> - The `regex` pattern

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | The placeholder's name |


* * *

<a name="SQL.FORMAT"></a>

### `SQL.FORMAT(query, values)` ⇒ <code>string</code>
Takes a query-template and replaces the `placeholders` with the values specified

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - The formatted `SQL` query

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | An `SQL` query-template. This utilizes `:NAME:` placeholders |
| values | <code>Object.&lt;string, (string\|number)&gt;</code> | The values to place into the query |


* * *

<a name="SQL.CLAUSE"></a>

### `SQL.CLAUSE(column, operator, condition, prefix)` ⇒ <code>string</code>
Formats a clause for use in a `SQL` query

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - The formatted `SQL` clause

| Param | Type | Description |
| --- | --- | --- |
| column | <code>string</code> | The column-name this clause pertains to |
| operator | <code>string</code> | The comparison operator (=|IN|EXISTS|REGEXP|...) |
| condition | <code>string</code> | The value the column should conform to |
| prefix | <code>string</code> | The type of clause (WHERE|AND|OR) |


* * *

<a name="SQL.TYPE"></a>

### `SQL.TYPE(field, next)` ⇒ <code>mysql.parser</code>
A default type-parser for SQL result columns

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>mysql.parser</code> - The next field's `parser`

| Param | Type | Description |
| --- | --- | --- |
| field | <code>mysql.Field</code> | A `MySQL`.`Field` object |
| next | <code>mysql.parser</code> | The next `Field` |


* * *

<a name="SQL.PAGE"></a>

### `SQL.PAGE(vals, threshold)` ⇒ <code>Object</code>
Restricts a pagination object to positive numbers and any specified thresholds

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>Object</code> - The restricted pagination object

| Param | Type | Description |
| --- | --- | --- |
| vals | <code>Object</code> | A pagination object, specifying a page number & result limit |
| threshold | <code>Object</code> | The page & number restrictions for the object |


* * *

<a name="SQL.JOIN"></a>

### `SQL.JOIN(vals, [filter], [coalesce], [convert])` ⇒ <code>string</code>
A reducer, which filters, coalesces, converts (transforms), and joins delimited string to build a complex query-clause

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - The transformed query-clause

| Param | Type | Description |
| --- | --- | --- |
| vals | <code>string</code> | Either a string or array of strings to include in the clause. Each subsequent filter/coalesce/converter will be applied to each string |
| [filter] | [<code>TFilter</code>](#TFilter) | A `TFilter` that will trickle down to the matching index of the `coalesce`/`converter` |
| [coalesce] | [<code>TCoalesce</code>](#TCoalesce) | A `TCoalesce` objects that will trickle down to the matching index of the `converter` |
| [convert] | [<code>CBConvert</code>](#CBConvert) | A `CBConvert` to handle custom transformationsmatching the index of the corresponding `filter` object. |


* * *

<a name="SQL.LIST"></a>

### `SQL.LIST(vals, [filters], [coalesces], [converters])` ⇒ <code>Array.&lt;string&gt;</code>
A reducer, which filters, coalesces, converts (transforms), and joins a list of delimited string tobuild a complex Array of query-clauses

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>Array.&lt;string&gt;</code> - The transformed Array of query-clauses

| Param | Type | Description |
| --- | --- | --- |
| vals | <code>string</code> \| <code>Array.&lt;string&gt;</code> | Either a string or array of strings to include in the clause. Each subsequent filter/coalesce/converter will be applied to each string |
| [filters] | [<code>TFilter</code>](#TFilter) \| [<code>Array.&lt;TFilter&gt;</code>](#TFilter) | An array of `TFilters` that will trickle down to the matching index of the `coalesce`/`converters` |
| [coalesces] | [<code>TCoalesce</code>](#TCoalesce) \| [<code>Array.&lt;TCoalesce&gt;</code>](#TCoalesce) | An array of `TCoalesces` objects that will trickle down to the matching index of the `converters` |
| [converters] | [<code>CBConvert</code>](#CBConvert) \| [<code>Array.&lt;CBConvert&gt;</code>](#CBConvert) | An array of `CBConverts` to handle custom transformations matching the index of the corresponding `filter` object. |


* * *

<a name="SQL.BRKT"></a>

### `SQL.BRKT(val, brackets, join)` ⇒ <code>string</code>
Concatenates an Array of values, separated by a specified string, and finally, wrapped in specifiedbrackets

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - The formatted expression

| Param | Type | Description |
| --- | --- | --- |
| val | <code>Array.&lt;string&gt;</code> | An array of values to wrap in brackets |
| brackets | <code>Array.&lt;string&gt;</code> | An array (length<=2) specifiying the opening and closing brackets |
| join | <code>string</code> | The string to separate the concatenations |


* * *

<a name="SQL.COALESCE"></a>

### `SQL.COALESCE()` ⇒ <code>string</code>
Not implemented yet.

**Kind**: static method of [<code>SQL</code>](#SQL)

* * *

<a name="SQL.CONCAT"></a>

### `SQL.CONCAT(...args)` ⇒ <code>string</code>
Creates an `CONCAT` expression for use in a `SQL` query

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - The formatted expression

| Param | Type | Description |
| --- | --- | --- |
| ...args | <code>string</code> \| <code>number</code> | The strings to concatenate |


* * *

<a name="SQL.CONCAT_WS"></a>

### `SQL.CONCAT_WS(separator, ...args)` ⇒ <code>string</code>
Creates an `CONCAT_WS` expression for use in a `SQL` query

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - The formatted expression

| Param | Type | Description |
| --- | --- | --- |
| separator | <code>string</code> | The string to separate the concatenations |
| ...args | <code>string</code> \| <code>number</code> | The strings to concatenate |


* * *

<a name="SQL.SOCKET"></a>

### `SQL.SOCKET([options])` ⇒ <code>string</code>
Allows you to create `SocketLinks` in a `SQL` query

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - A column `SELECT` statement that formats `SocketLink` string within a `SQL` query

| Param | Type | Default |
| --- | --- | --- |
| [options] | <code>Object</code> | <code>{link:&quot;&quot;,columns:null,escapes:1}</code> |


* * *

<a name="SQL.LIMIT"></a>

### `SQL.LIMIT(lmt)` ⇒ <code>string</code>
Creates an `LIMIT` clause for use in a `SQL` query

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - The formatted clause

| Param | Type | Description |
| --- | --- | --- |
| lmt | <code>number</code> | The limit value |


* * *

<a name="SQL.OFFSET"></a>

### `SQL.OFFSET(ofs)` ⇒ <code>string</code>
Creates an `OFFSET` clause for use in a `SQL` query

**Kind**: static method of [<code>SQL</code>](#SQL)
**Returns**: <code>string</code> - The formatted clause

| Param | Type | Description |
| --- | --- | --- |
| ofs | <code>number</code> | The offset value |


* * *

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
