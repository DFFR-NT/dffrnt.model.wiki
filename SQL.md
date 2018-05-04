__A collection of SQL Utilities__

**Kind**: global class

* **[SQL](#)**
    * **[Callers](#callers)**
        * [<code>.QRY(instatiate<sup>_opt_</sup>)</code>](#SQL.QRY) ⇒ [<code>QRY</code>](QRY)
        * [<code>.SLC(...columns<sup>_opt_</sup>)</code>](#SQL.SLC) ⇒ [<code>QRY</code>](QRY)
        * [<code>.INS(table, ...columns)</code>](#SQL.INS) ⇒ [<code>QRY</code>](QRY)
        * [<code>.UPD(table, ...options)</code>](#SQL.UPD) ⇒ [<code>QRY</code>](QRY)
        * [<code>.DEL()</code>](#SQL.DEL) ⇒ [<code>QRY</code>](QRY)
    * **[Statics](#statics)**
        * [<code>.PLACEHOLD(key)</code>](#SQL.PLACEHOLD) ⇒ <code>RegExp</code>
        * [<code>.FORMAT(query, values)</code>](#SQL.FORMAT) ⇒ <code>string</code>
        * [<code>.CLAUSE(column, operator, condition, prefix)</code>](#SQL.CLAUSE) ⇒ <code>string</code>
        * [<code>.TYPE(field, next)</code>](#SQL.TYPE) ⇒ <code>mysql.parser</code>
        * [<code>.PAGE(vals, threshold)</code>](#SQL.PAGE) ⇒ <code>Object</code>
        * [<code>.JOIN(vals, filter<sup>_opt_</sup>, coalesce<sup>_opt_</sup>, convert<sup>_opt_</sup>)</code>](#SQL.JOIN) ⇒ <code>string</code>
        * [<code>.LIST(vals, filters<sup>_opt_</sup>, coalesces<sup>_opt_</sup>, converters<sup>_opt_</sup>)</code>](#SQL.LIST) ⇒ <code>Array&lt;string&gt;</code>
        * [<code>.BRKT(val, brackets, join)</code>](#SQL.BRKT) ⇒ <code>string</code>
        * [<code>.COALESCE()</code>](#SQL.COALESCE) ⇒ <code>string</code>
        * [<code>.CONCAT(...args)</code>](#SQL.CONCAT) ⇒ <code>string</code>
        * [<code>.CONCAT_WS(separator, ...args)</code>](#SQL.CONCAT_WS) ⇒ <code>string</code>
        * [<code>.SOCKET(options<sup>_opt_</sup>)</code>](#SQL.SOCKET) ⇒ <code>string</code>
        * [<code>.LIMIT(lmt)</code>](#SQL.LIMIT) ⇒ <code>string</code>
        * [<code>.OFFSET(ofs)</code>](#SQL.OFFSET) ⇒ <code>string</code>


* * *

# Callers

<a name="SQL.QRY"></a>

### <code>SQL.QRY(instatiate<sup>_opt_</sup>)</code> ⇒ [<code>QRY</code>](QRY#QRY)
_Instantiates a new `QRY` object, unless otherwise specified_
* **Kind**: static method of [<code>SQL</code>](QRY#SQL)
* **Returns**: [<code>QRY</code>](QRY#QRY) - An instatiated `QRY` object, unless otherwise specified

| Param | Type | Default | Description |
| --- | :---: | --- | --- |
| **instatiate** <sup>_opt_</sup> | <code>boolean</code> | <code>true</code> | if `false`, does NOT instatiate the `QRY` |


* * *

<a name="SQL.SLC"></a>

### <code>SQL.SLC(...columns<sup>_opt_</sup>)</code> ⇒ [<code>QRY</code>](QRY#QRY)
_Begin a `SELECT` statement_
* **Kind**: static method of [<code>SQL</code>](QRY#SQL)
* **Returns**: [<code>QRY</code>](QRY#QRY) - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **...columns** <sup>_opt_</sup> | <code>string</code> \| <code>Object.&lt;string, string&gt;</code> | The columns to`SELECT` |


* * *

<a name="SQL.INS"></a>

### <code>SQL.INS(table, ...columns)</code> ⇒ [<code>QRY</code>](QRY#QRY)
_Begin a `INSERT` statement_
* **Kind**: static method of [<code>SQL</code>](QRY#SQL)
* **Returns**: [<code>QRY</code>](QRY#QRY) - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **table** | <code>string</code> | The table recieving `INSERTS` |
| **...columns** | <code>string</code> | The columns recieving `VALUES` |


* * *

<a name="SQL.UPD"></a>

### <code>SQL.UPD(table, ...options)</code> ⇒ [<code>QRY</code>](QRY#QRY)
_Begin a `UPDATE` statement_
* **Kind**: static method of [<code>SQL</code>](QRY#SQL)
* **Returns**: [<code>QRY</code>](QRY#QRY) - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **table** | <code>string</code> | The table recieving `UPDATES` |
| **...options** | <code>string</code> | An optional `identifer` and `database` for the table |


* * *

<a name="SQL.DEL"></a>

### <code>SQL.DEL()</code> ⇒ [<code>QRY</code>](QRY#QRY)
_Begin a `DELETE` statement_
* **Kind**: static method of [<code>SQL</code>](QRY#SQL)
* **Returns**: [<code>QRY</code>](QRY#QRY) - The `QRY` instance chain

* * *

# Statics

<a name="SQL.PLACEHOLD"></a>

### <code>SQL.PLACEHOLD(key)</code> ⇒ <code>RegExp</code>
_Creates a `regex` pattern to match a query-template placeholder_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>RegExp</code> - The `regex` pattern

| Param | Type | Description |
| --- | :---: | --- |
| **key** | <code>string</code> | The placeholder's name |


* * *

<a name="SQL.FORMAT"></a>

### <code>SQL.FORMAT(query, values)</code> ⇒ <code>string</code>
_Takes a query-template and replaces the `placeholders` with the values specified_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - The formatted `SQL` query

| Param | Type | Description |
| --- | :---: | --- |
| **query** | <code>string</code> | An `SQL` query-template. This utilizes `:NAME:` placeholders |
| **values** | <code>Object.&lt;string, (string\|number)&gt;</code> | The values to place into the query |


* * *

<a name="SQL.CLAUSE"></a>

### <code>SQL.CLAUSE(column, operator, condition, prefix)</code> ⇒ <code>string</code>
_Formats a clause for use in a `SQL` query_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - The formatted `SQL` clause

| Param | Type | Description |
| --- | :---: | --- |
| **column** | <code>string</code> | The column-name this clause pertains to |
| **operator** | <code>string</code> | The comparison operator (=|IN|EXISTS|REGEXP|...) |
| **condition** | <code>string</code> | The value the column should conform to |
| **prefix** | <code>string</code> | The type of clause (WHERE|AND|OR) |


* * *

<a name="SQL.TYPE"></a>

### <code>SQL.TYPE(field, next)</code> ⇒ <code>mysql.parser</code>
_A default type-parser for SQL result columns_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>mysql.parser</code> - The next field's `parser`

| Param | Type | Description |
| --- | :---: | --- |
| **field** | <code>mysql.Field</code> | A `MySQL`.`Field` object |
| **next** | <code>mysql.parser</code> | The next `Field` |


* * *

<a name="SQL.PAGE"></a>

### <code>SQL.PAGE(vals, threshold)</code> ⇒ <code>Object</code>
_Restricts a pagination object to positive numbers and any specified thresholds_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>Object</code> - The restricted pagination object

| Param | Type | Description |
| --- | :---: | --- |
| **vals** | <code>Object</code> | A pagination object, specifying a page number & result limit |
| **threshold** | <code>Object</code> | The page & number restrictions for the object |


* * *

<a name="SQL.JOIN"></a>

### <code>SQL.JOIN(vals, filter<sup>_opt_</sup>, coalesce<sup>_opt_</sup>, convert<sup>_opt_</sup>)</code> ⇒ <code>string</code>
_A reducer, which filters, coalesces, converts (transforms), and joins delimited string to build a complex query-clause_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - The transformed query-clause

| Param | Type | Description |
| --- | :---: | --- |
| **vals** | <code>string</code> | Either a string or array of strings to include in the clause. Each subsequent filter/coalesce/converter will be applied to each string |
| **filter** <sup>_opt_</sup> | [<code>TFilter</code>](Types#TFilter) | A `TFilter` that will trickle down to the matching index of the `coalesce`/`converter` |
| **coalesce** <sup>_opt_</sup> | [<code>TCoalesce</code>](Types#TCoalesce) | A `TCoalesce` objects that will trickle down to the matching index of the `converter` |
| **convert** <sup>_opt_</sup> | [<code>CBConvert</code>](Types#CBConvert) | A `CBConvert` to handle custom transformationsmatching the index of the corresponding `filter` object. |


* * *

<a name="SQL.LIST"></a>

### <code>SQL.LIST(vals, filters<sup>_opt_</sup>, coalesces<sup>_opt_</sup>, converters<sup>_opt_</sup>)</code> ⇒ <code>Array&lt;string&gt;</code>
_A reducer, which filters, coalesces, converts (transforms), and joins a list of delimited string tobuild a complex Array of query-clauses_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>Array&lt;string&gt;</code> - The transformed Array of query-clauses

| Param | Type | Description |
| --- | :---: | --- |
| **vals** | <code>string</code> \| <code>Array&lt;string&gt;</code> | Either a string or array of strings to include in the clause. Each subsequent filter/coalesce/converter will be applied to each string |
| **filters** <sup>_opt_</sup> | [<code>TFilter</code>](Types#TFilter) \| [<code>Array&lt;TFilter&gt;</code>](Types#TFilter) | An array of `TFilters` that will trickle down to the matching index of the `coalesce`/`converters` |
| **coalesces** <sup>_opt_</sup> | [<code>TCoalesce</code>](Types#TCoalesce) \| [<code>Array&lt;TCoalesce&gt;</code>](Types#TCoalesce) | An array of `TCoalesces` objects that will trickle down to the matching index of the `converters` |
| **converters** <sup>_opt_</sup> | [<code>CBConvert</code>](Types#CBConvert) \| [<code>Array&lt;CBConvert&gt;</code>](Types#CBConvert) | An array of `CBConverts` to handle custom transformations matching the index of the corresponding `filter` object. |


* * *

<a name="SQL.BRKT"></a>

### <code>SQL.BRKT(val, brackets, join)</code> ⇒ <code>string</code>
_Concatenates an Array of values, separated by a specified string, and finally, wrapped in specifiedbrackets_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - The formatted expression

| Param | Type | Description |
| --- | :---: | --- |
| **val** | <code>Array&lt;string&gt;</code> | An array of values to wrap in brackets |
| **brackets** | <code>Array&lt;string&gt;</code> | An array (length<=2) specifiying the opening and closing brackets |
| **join** | <code>string</code> | The string to separate the concatenations |


* * *

<a name="SQL.COALESCE"></a>

### <code>SQL.COALESCE()</code> ⇒ <code>string</code>
_Not implemented yet._
* **Kind**: static method of [<code>SQL</code>](#SQL)

* * *

<a name="SQL.CONCAT"></a>

### <code>SQL.CONCAT(...args)</code> ⇒ <code>string</code>
_Creates an `CONCAT` expression for use in a `SQL` query_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - The formatted expression

| Param | Type | Description |
| --- | :---: | --- |
| **...args** | <code>string</code> \| <code>number</code> | The strings to concatenate |


* * *

<a name="SQL.CONCAT_WS"></a>

### <code>SQL.CONCAT_WS(separator, ...args)</code> ⇒ <code>string</code>
_Creates an `CONCAT_WS` expression for use in a `SQL` query_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - The formatted expression

| Param | Type | Description |
| --- | :---: | --- |
| **separator** | <code>string</code> | The string to separate the concatenations |
| **...args** | <code>string</code> \| <code>number</code> | The strings to concatenate |


* * *

<a name="SQL.SOCKET"></a>

### <code>SQL.SOCKET(options<sup>_opt_</sup>)</code> ⇒ <code>string</code>
_Allows you to create `SocketLinks` in a `SQL` query_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - A column `SELECT` statement that formats `SocketLink` string within a `SQL` query

| Param | Type | Default |
| --- | :---: | --- |
| **options** <sup>_opt_</sup> | <code>Object</code> | <code>{link:&quot;&quot;,columns:null,escapes:1}</code> |


* * *

<a name="SQL.LIMIT"></a>

### <code>SQL.LIMIT(limit)</code> ⇒ <code>string</code>
_Creates an `LIMIT` clause for use in a `SQL` query_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - The formatted clause

| Param | Type | Description |
| --- | :---: | --- |
| **limit** | <code>number</code> | The limit value |


* * *

<a name="SQL.OFFSET"></a>

### <code>SQL.OFFSET(offset)</code> ⇒ <code>string</code>
_Creates an `OFFSET` clause for use in a `SQL` query_
* **Kind**: static method of [<code>SQL</code>](#SQL)
* **Returns**: <code>string</code> - The formatted clause

| Param | Type | Description |
| --- | :---: | --- |
| ** offset** | <code>number</code> | The offset value |


* * *