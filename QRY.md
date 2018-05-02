## QRY ⇐ <code>EPROXY</code>
Creates `SQL` queries with integrity in mind

**Kind**: global class
**Extends**: <code>EPROXY</code>

* [QRY](#QRY) ⇐ <code>EPROXY</code>
    * [`new QRY([debug])`](#new_QRY_new)
    * **[Statements](#statements)**
        * [`.SLC()`](#QRY+SLC) ⇒ `this`
        * [`.INS(table, [...columns])`](#QRY+INS) ⇒ `this`
        * [`.UPD(table, ...options)`](#QRY+UPD) ⇒ `this`
        * [`.DEL()`](#QRY+DEL) ⇒ `this`
    * **[Columns](#columns)**
        * [`.VALUES(...values)`](#QRY+VALUES) ⇒ `this`
        * [`.SET(sets)`](#QRY+SET) ⇒ `this`
    * **[Tables](#tables)**
        * [`.FROM(table, [identifier], [database])`](#QRY+FROM) ⇒ `this`
        * [`.JOIN(kind, table, [identifier], [on], [database])`](#QRY+JOIN) ⇒ `this`
        * [`.UNI([ALL])`](#QRY+UNI) ⇒ `this`
    * **[Clauses](#clauses)**
        * [`.WHR([what], [is], [to])`](#QRY+WHR) ⇒ `this`
        * [`.AND([what], [is], [to])`](#QRY+AND) ⇒ `this`
        * [`.OR([what], [is], [to])`](#QRY+OR) ⇒ `this`
        * [`.ON([what], [is], [to])`](#QRY+ON) ⇒ `this`
    * **[Operators](#operators)**
        * [`.IN`](#QRY+IN) ⇒ `this`
        * [`.EX`](#QRY+EX) ⇒ `this`
        * [`.EQ`](#QRY+EQ) ⇒ `this`
        * [`.NE`](#QRY+NE) ⇒ `this`
        * [`.GT`](#QRY+GT) ⇒ `this`
        * [`.LT`](#QRY+LT) ⇒ `this`
        * [`.GE`](#QRY+GE) ⇒ `this`
        * [`.LE`](#QRY+LE) ⇒ `this`
        * [`.LK`](#QRY+LK) ⇒ `this`
        * [`.RX`](#QRY+RX) ⇒ `this`
        * [`.RL`](#QRY+RL) ⇒ `this`
        * [`.BT`](#QRY+BT) ⇒ `this`
        * [`.IS`](#QRY+IS) ⇒ `this`
        * [`.NOT`](#QRY+NOT) ⇒ `this`
    * **[Aggregates](#aggregates)**
        * [`.GRP(...columns)`](#QRY+GRP) ⇒ `this`
        * [`.ORD(...columns)`](#QRY+ORD) ⇒ `this`
    * **[Options](#options)**
        * [`.LMT(limit)`](#QRY+LMT) ⇒ `this`
        * [`.OFS(offset)`](#QRY+OFS) ⇒ `this`
    * **[Methods](#methods)**
        * [`.toArgs()`](#QRY+toArgs) ⇒ `Array.<DCT>`
        * [`.toString()`](#QRY+toString) ⇒ `string`
        * [`.toSQL()`](#QRY+toSQL) ⇒ `string`
        * [`.toPretty()`](#QRY+toPretty) ⇒ `string`
    * **[Static](#static)**
        * [`.test()`](#QRY.test) ⇒ `Array.<string>`


* * *

<a name="new_QRY_new"></a>

### `new QRY([debug])`
Creates an instance of QRY.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [debug] | <code>boolean</code> | <code>false</code> | A flag for Debugging purposes |


* * *

## Statements

<a name="QRY+SLC"></a>

### `QRY.SLC()` ⇒ <code>this</code>
Begin a `SELECT` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

* * *

<a name="QRY+INS"></a>

### `QRY.INS(table, [...columns])` ⇒ <code>this</code>
Begin a `INSERT` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| table | <code>string</code> | The table recieving `INSERTS` |
| [...columns] | <code>string</code> | The columns recieving `VALUES` |


* * *

<a name="QRY+UPD"></a>

### `QRY.UPD(table, ...options)` ⇒ <code>this</code>
Begin a `UPDATE` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| table | <code>string</code> | The table recieving `UPDATES` |
| ...options | <code>string</code> | An optional `identifer` and `database` for the table |


* * *

<a name="QRY+DEL"></a>

### `QRY.DEL()` ⇒ <code>this</code>
Begin a `DELETE` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

* * *

## Columns

<a name="QRY+VALUES"></a>

### `QRY.VALUES(...values)` ⇒ <code>this</code>
Designate `VALUES` of which to `INSERT`

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| ...values | <code>Array.&lt;string&gt;</code> | The `VALUES` lists for each `INSERT` |


* * *

<a name="QRY+SET"></a>

### `QRY.SET(sets)` ⇒ <code>this</code>
Designate columns and values of which to `UPDATE`

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| sets | <code>Object.&lt;string, \*&gt;</code> | An object of `columns` and the `values` they'll be `SET` to |


* * *

## Tables

<a name="QRY+FROM"></a>

### `QRY.FROM(table, [identifier], [database])` ⇒ <code>this</code>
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

### `QRY.JOIN(kind, table, [identifier], [on], [database])` ⇒ <code>this</code>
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

### `QRY.UNI([ALL])` ⇒ <code>this</code>
Designate a table `UNION` in the query

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [ALL] | <code>boolean</code> | <code>false</code> | If true; this will be `UNION ALL` (removes duplicate) |


* * *

## Clauses

<a name="QRY+WHR"></a>

### `QRY.WHR([what], [is], [to])` ⇒ <code>this</code>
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

### `QRY.AND([what], [is], [to])` ⇒ <code>this</code>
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

### `QRY.OR([what], [is], [to])` ⇒ <code>this</code>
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

### `QRY.ON([what], [is], [to])` ⇒ <code>this</code>
An `ON` clause

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| [what] | <code>string</code> \| <code>number</code> | The left side of the clause |
| [is] | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| [to] | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

## Operators

<a name="QRY+IN"></a>

### `QRY.IN` ⇒ <code>this</code>
An `IN(...items)` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+EX"></a>

### `QRY.EX` ⇒ <code>this</code>
An `EXISTS(QRY)` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+EQ"></a>

### `QRY.EQ` ⇒ <code>this</code>
A `=` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+NE"></a>

### `QRY.NE` ⇒ <code>this</code>
A `<>` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+GT"></a>

### `QRY.GT` ⇒ <code>this</code>
A `>` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+LT"></a>

### `QRY.LT` ⇒ <code>this</code>
A `<` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+GE"></a>

### `QRY.GE` ⇒ <code>this</code>
A `>=` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+LE"></a>

### `QRY.LE` ⇒ <code>this</code>
A `<=` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+LK"></a>

### `QRY.LK` ⇒ <code>this</code>
A `LIKE` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+RX"></a>

### `QRY.RX` ⇒ <code>this</code>
A `REGEXP` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+RL"></a>

### `QRY.RL` ⇒ <code>this</code>
A `RLIKE` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+BT"></a>

### `QRY.BT` ⇒ <code>this</code>
A `BETWEEN` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+IS"></a>

### `QRY.IS` ⇒ <code>this</code>
A `IS` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

<a name="QRY+NOT"></a>

### `QRY.NOT` ⇒ <code>this</code>
A `NOT` operator

**Kind**: instance property of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain
**Read only**: true

* * *

## Aggregates

<a name="QRY+GRP"></a>

### `QRY.GRP(...columns)` ⇒ <code>this</code>
A `GROUP BY` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| ...columns | <code>string</code> | The columns to `GROUP BY` |


* * *

<a name="QRY+ORD"></a>

### `QRY.ORD(...columns)` ⇒ <code>this</code>
An `ORDER BY` statement

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| ...columns | <code>string</code> | The columns to `ORDER BY` |


* * *

## Options

<a name="QRY+LMT"></a>

### `QRY.LMT(limit)` ⇒ <code>this</code>
A `LIMIT` for the query

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| limit | <code>number</code> | The amount to `LIMIT` the query by |


* * *

<a name="QRY+OFS"></a>

### `QRY.OFS(offset)` ⇒ <code>this</code>
An `OFFSET` for a `LIMIT`

**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | --- | --- |
| offset | <code>number</code> | The `OFFSET` to start the `LIMIT` at |


* * *

## Methods

<a name="QRY+toArgs"></a>

### `QRY.toArgs()` ⇒ <code>Array.&lt;DCT&gt;</code>
**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>Array.&lt;DCT&gt;</code> - The raw arguments used for formatting

* * *

<a name="QRY+toString"></a>

### `QRY.toString()` ⇒ <code>string</code>
**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>string</code> - A formatted query-string

* * *

<a name="QRY+toSQL"></a>

### `QRY.toSQL()` ⇒ <code>string</code>
**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>string</code> - A collapsed query-string

* * *

<a name="QRY+toPretty"></a>

### `QRY.toPretty()` ⇒ <code>string</code>
**Kind**: instance method of [<code>QRY</code>](#QRY)
**Returns**: <code>string</code> - A formatted query-string with color

* * *

## Static

<a name="QRY.test"></a>

### `QRY.test()` ⇒ <code>Array.&lt;string&gt;</code>
Yields an `Array` of formatted exmaples

**Kind**: static method of [<code>QRY</code>](#QRY)
**Returns**: <code>Array.&lt;string&gt;</code> - An `Array` of formatted exmaples


* * *
