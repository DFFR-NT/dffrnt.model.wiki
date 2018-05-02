## Contents

> 1. [Classes](#classes)
>    > 1. _[QRY](#qry) –– Creates `SQL` queries with integrity in mind._
>    >    * [Members](#members)
>    >    * [Methods](#methods)
> 1. [Mixins](#mixins)
>    > 1. _[DBSettings](#dbsettings) : **`object`**_
>    >    * Describes the `global` database `server` settings.
> 1. [TypeDefs](#typedefs)
>    > 1. _[DBConfig](#dbconfig) : **`object`**_
>    >    * Describes the `global` database `settings`.`Config` object (used for all `pool` servers).
>    > 1. _[DBServer](#dbserver) : **`object`**_
>    >    * Describes the connection info for a DB Pool `server` specified in `settings`.`Pool`.
>    > 1. _[CBsuccess](#cbsuccess) : **`callback `**_
>    >    * A `callback` to handle the **MySQL** connection `pool` that was successfully acquired.
>    > 1. _[CBfailure](#cbfailure) : **`callback`**_
>    >    * A `callback` to handle the failure to aquire a **MySQL** connection `pool`.

<dl>
<dt><a href="#QModifier">`QModifier`</a> : <code>object</code></dt>
<dd><p>Options for <code>FROM|JOIN</code> statements</p>
</dd>
<dt><a href="#TFilter">`TFilter`</a> : <code>object</code></dt>
<dd><p>An object used to filter a delimited string based on a <code>RegExp</code> pattern.</p>
</dd>
<dt><a href="#TCoalesce">`TCoalesce`</a> : <code>object</code></dt>
<dd><p>An array of <code>coalesce</code> objects that will trickle down to the matching index of the <code>converters</code></p>
</dd>
<dt><a href="#CBConvert">`CBConvert`</a> : <code>function</code></dt>
<dd><p>A <code>callback</code> to handle an custom transformations for each filter.</p>
</dd>
</dl>

* * *

# Classes

<a name="QRY"></a>

## QRY ⇐ <code>module:dffrnt.utils/EPROXY</code>
Creates `SQL` queries with integrity in mind

**Kind**: global class
**Extends**: <code>module:dffrnt.utils/EPROXY</code>

* [QRY](#QRY) ⇐ <code>module:dffrnt.utils/EPROXY</code>
    * [`new QRY([debug])`](#new_QRY_new)
    * _instance_
        * [`.IN`](#QRY+IN) ⇒ <code>this</code>
        * [`.EX`](#QRY+EX) ⇒ <code>this</code>
        * [`.EQ`](#QRY+EQ) ⇒ <code>this</code>
        * [`.NE`](#QRY+NE) ⇒ <code>this</code>
        * [`.GT`](#QRY+GT) ⇒ <code>this</code>
        * [`.LT`](#QRY+LT) ⇒ <code>this</code>
        * [`.GE`](#QRY+GE) ⇒ <code>this</code>
        * [`.LE`](#QRY+LE) ⇒ <code>this</code>
        * [`.LK`](#QRY+LK) ⇒ <code>this</code>
        * [`.RX`](#QRY+RX) ⇒ <code>this</code>
        * [`.RL`](#QRY+RL) ⇒ <code>this</code>
        * [`.BT`](#QRY+BT) ⇒ <code>this</code>
        * [`.IS`](#QRY+IS) ⇒ <code>this</code>
        * [`.NOT`](#QRY+NOT) ⇒ <code>this</code>
        * [`.SLC()`](#QRY+SLC) ⇒ <code>this</code>
        * [`.INS(table, [...columns])`](#QRY+INS) ⇒ <code>this</code>
        * [`.UPD(table, ...options)`](#QRY+UPD) ⇒ <code>this</code>
        * [`.DEL()`](#QRY+DEL) ⇒ <code>this</code>
        * [`.VALUES(...values)`](#QRY+VALUES) ⇒ <code>this</code>
        * [`.SET(sets)`](#QRY+SET) ⇒ <code>this</code>
        * [`.FROM(table, [identifier], [database])`](#QRY+FROM) ⇒ <code>this</code>
        * [`.JOIN(kind, table, [identifier], [on], [database])`](#QRY+JOIN) ⇒ <code>this</code>
        * [`.UNI([ALL])`](#QRY+UNI) ⇒ <code>this</code>
        * [`.WHR([what], [is], [to])`](#QRY+WHR) ⇒ <code>this</code>
        * [`.AND([what], [is], [to])`](#QRY+AND) ⇒ <code>this</code>
        * [`.OR([what], [is], [to])`](#QRY+OR) ⇒ <code>this</code>
        * [`.ON([what], [is], [to])`](#QRY+ON) ⇒ <code>this</code>
        * [`.GRP(...columns)`](#QRY+GRP) ⇒ <code>this</code>
        * [`.ORD(...columns)`](#QRY+ORD) ⇒ <code>this</code>
        * [`.LMT(limit)`](#QRY+LMT) ⇒ <code>this</code>
        * [`.OFS(offset)`](#QRY+OFS) ⇒ <code>this</code>
        * [`.toArgs()`](#QRY+toArgs) ⇒ <code>Array.&lt;DCT&gt;</code>
        * [`.toString()`](#QRY+toString) ⇒ <code>string</code>
        * [`.toSQL()`](#QRY+toSQL) ⇒ <code>string</code>
        * [`.toPretty()`](#QRY+toPretty) ⇒ <code>string</code>
    * _static_
        * [`.test()`](#QRY.test) ⇒ <code>Array.&lt;string&gt;</code>


* * *

<a name="new_QRY_new"></a>

### `new QRY([debug])`
Creates an instance of QRY.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [debug] | <code>boolean</code> | <code>false</code> | A flag for Debugging purposes |


* * *

<a name="QRY+IN"></a>

### `qrY.IN` ⇒ <code>this</code>
An `IN(...items)` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+EX"></a>

### `qrY.EX` ⇒ <code>this</code>
An `EXISTS(QRY)` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+EQ"></a>

### `qrY.EQ` ⇒ <code>this</code>
A `=` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+NE"></a>

### `qrY.NE` ⇒ <code>this</code>
A `<>` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+GT"></a>

### `qrY.GT` ⇒ <code>this</code>
A `>` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+LT"></a>

### `qrY.LT` ⇒ <code>this</code>
A `<` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+GE"></a>

### `qrY.GE` ⇒ <code>this</code>
A `>=` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+LE"></a>

### `qrY.LE` ⇒ <code>this</code>
A `<=` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+LK"></a>

### `qrY.LK` ⇒ <code>this</code>
A `LIKE` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+RX"></a>

### `qrY.RX` ⇒ <code>this</code>
A `REGEXP` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+RL"></a>

### `qrY.RL` ⇒ <code>this</code>
A `RLIKE` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+BT"></a>

### `qrY.BT` ⇒ <code>this</code>
A `BETWEEN` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+IS"></a>

### `qrY.IS` ⇒ <code>this</code>
A `IS` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+NOT"></a>

### `qrY.NOT` ⇒ <code>this</code>
A `NOT` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+SLC"></a>

### `qrY.SLC()` ⇒ <code>this</code>
Begin a `SELECT` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

* * *

<a name="QRY+INS"></a>

### `qrY.INS(table, [...columns])` ⇒ <code>this</code>
Begin a `INSERT` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| table | <code>string</code> | The table recieving `INSERTS` |
| [...columns] | <code>string</code> | The columns recieving `VALUES` |


* * *

<a name="QRY+UPD"></a>

### `qrY.UPD(table, ...options)` ⇒ <code>this</code>
Begin a `UPDATE` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| table | <code>string</code> | The table recieving `UPDATES` |
| ...options | <code>string</code> | An optional `identifer` and `database` for the table |


* * *

<a name="QRY+DEL"></a>

### `qrY.DEL()` ⇒ <code>this</code>
Begin a `DELETE` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

* * *

<a name="QRY+VALUES"></a>

### `qrY.VALUES(...values)` ⇒ <code>this</code>
Designate `VALUES` of which to `INSERT`

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| ...values | <code>Array.&lt;string&gt;</code> | The `VALUES` lists for each `INSERT` |


* * *

<a name="QRY+SET"></a>

### `qrY.SET(sets)` ⇒ <code>this</code>
Designate columns and values of which to `UPDATE`

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| sets | <code>Object.&lt;string, \*&gt;</code> | An object of `columns` and the `values` they'll be `SET` to |


* * *

<a name="QRY+FROM"></a>

### `qrY.FROM(table, [identifier], [database])` ⇒ <code>this</code>
Designate first table the query pertains to

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| table | <code>string</code> \| [<code>QRY</code>](#QRY) | The name of the `FROM` table, or a `QRY` object |
| [identifier] | <code>string</code> | The `AS` identifier; if needed |
| [database] | <code>string</code> | The database of this table; if needed |


* * *

<a name="QRY+JOIN"></a>

### `qrY.JOIN(kind, table, [identifier], [on], [database])` ⇒ <code>this</code>
Designate any a table to `JOIN` in the query

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| kind | <code>string</code> | The type of `JOIN` (INNER|LEFT|RIGHT|FULL) |
| table | <code>string</code> \| [<code>QRY</code>](#QRY) | The name of the `JOIN` table, or a `QRY` object |
| [identifier] | <code>string</code> | The `AS` identifier; if needed |
| [on] | <code>Object</code> | The `JOIN` condition; if needed |
| [database] | <code>string</code> | The database of this table; if needed |


* * *

<a name="QRY+UNI"></a>

### `qrY.UNI([ALL])` ⇒ <code>this</code>
Designate a table `UNION` in the query

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [ALL] | <code>boolean</code> | <code>false</code> | If true; this will be `UNION ALL` (removes duplicate) |


* * *

<a name="QRY+WHR"></a>

### `qrY.WHR([what], [is], [to])` ⇒ <code>this</code>
The `WHERE` clause

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| [what] | <code>string</code> \| <code>number</code> | The left side of the clause |
| [is] | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| [to] | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

<a name="QRY+AND"></a>

### `qrY.AND([what], [is], [to])` ⇒ <code>this</code>
An `AND` clause

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| [what] | <code>string</code> \| <code>number</code> | The left side of the clause |
| [is] | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| [to] | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

<a name="QRY+OR"></a>

### `qrY.OR([what], [is], [to])` ⇒ <code>this</code>
An `OR` clause

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| [what] | <code>string</code> \| <code>number</code> | The left side of the clause |
| [is] | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| [to] | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

<a name="QRY+ON"></a>

### `qrY.ON([what], [is], [to])` ⇒ <code>this</code>
An `ON` clause

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| [what] | <code>string</code> \| <code>number</code> | The left side of the clause |
| [is] | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| [to] | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

<a name="QRY+GRP"></a>

### `qrY.GRP(...columns)` ⇒ <code>this</code>
A `GROUP BY` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| ...columns | <code>string</code> | The columns to `GROUP BY` |


* * *

<a name="QRY+ORD"></a>

### `qrY.ORD(...columns)` ⇒ <code>this</code>
An `ORDER BY` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| ...columns | <code>string</code> | The columns to `ORDER BY` |


* * *

<a name="QRY+LMT"></a>

### `qrY.LMT(limit)` ⇒ <code>this</code>
A `LIMIT` for the query

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| limit | <code>number</code> | The amount to `LIMIT` the query by |


* * *

<a name="QRY+OFS"></a>

### `qrY.OFS(offset)` ⇒ <code>this</code>
An `OFFSET` for a `LIMIT`

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| offset | <code>number</code> | The `OFFSET` to start the `LIMIT` at |


* * *

<a name="QRY+toArgs"></a>

### `qrY.toArgs()` ⇒ <code>Array.&lt;DCT&gt;</code>
**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>Array.&lt;DCT&gt;</code> - The raw arguments used for formatting

* * *

<a name="QRY+toString"></a>

### `qrY.toString()` ⇒ <code>string</code>
**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>string</code> - A formatted query-string

* * *

<a name="QRY+toSQL"></a>

### `qrY.toSQL()` ⇒ <code>string</code>
**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>string</code> - A collapsed query-string

* * *

<a name="QRY+toPretty"></a>

### `qrY.toPretty()` ⇒ <code>string</code>
**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>string</code> - A formatted query-string with color

* * *

<a name="QRY.test"></a>

### `QRY.test()` ⇒ <code>Array.&lt;string&gt;</code>
Yields an `Array` of formatted exmaples

**Kind**: static method of [<code>QRY</code>](#QRY)
**Returns**: <code>Array.&lt;string&gt;</code> - An `Array` of formatted exmaples

* * *

## Typedefs

