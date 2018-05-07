_Creates `SQL` queries with integrity in mind_
**Kind**: global class

**Extends**: <code>EPROXY</code>

* **[QRY](#) ⇐ <code>EPROXY</code>**
    * [<code>new QRY(debug<sup>_opt_</sup>)</code>](#new_QRY_new)
    * **[Statements](#statements)**
        * [<code>.SLC()</code>](#QRY+SLC) ⇒ `this`
        * [<code>.INS(table, ...columns<sup>_opt_</sup>)</code>](#QRY+INS) ⇒ `this`
        * [<code>.UPD(table, ...options)</code>](#QRY+UPD) ⇒ `this`
        * [<code>.DEL()</code>](#QRY+DEL) ⇒ `this`
    * **[Columns](#columns)**
        * [<code>.VALUES(...values)</code>](#QRY+VALUES) ⇒ `this`
        * [<code>.SET(sets)</code>](#QRY+SET) ⇒ `this`
    * **[Tables](#tables)**
        * [<code>.FROM(table, identifier<sup>_opt_</sup>, database<sup>_opt_</sup>)</code>](#QRY+FROM) ⇒ `this`
        * [<code>.JOIN(kind, table, identifier<sup>_opt_</sup>, on<sup>_opt_</sup>, database<sup>_opt_</sup>)</code>](#QRY+JOIN) ⇒ `this`
        * [<code>.UNI(ALL<sup>_opt_</sup>)</code>](#QRY+UNI) ⇒ `this`
    * **[Clauses](#clauses)**
        * [<code>.WHR(what<sup>_opt_</sup>, is<sup>_opt_</sup>, to<sup>_opt_</sup>)</code>](#QRY+WHR) ⇒ `this`
        * [<code>.AND(what<sup>_opt_</sup>, is<sup>_opt_</sup>, to<sup>_opt_</sup>)</code>](#QRY+AND) ⇒ `this`
        * [<code>.OR(what<sup>_opt_</sup>, is<sup>_opt_</sup>, to<sup>_opt_</sup>)</code>](#QRY+OR) ⇒ `this`
        * [<code>.ON(what<sup>_opt_</sup>, is<sup>_opt_</sup>, to<sup>_opt_</sup>)</code>](#QRY+ON) ⇒ `this`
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
        * [<code>.GRP(...columns)</code>](#QRY+GRP) ⇒ `this`
        * [<code>.ORD(...columns)</code>](#QRY+ORD) ⇒ `this`
    * **[Options](#options)**
        * [<code>.LMT(limit)</code>](#QRY+LMT) ⇒ `this`
        * [<code>.OFS(offset)</code>](#QRY+OFS) ⇒ `this`
    * **[Methods](#methods)**
        * [<code>.toArgs()</code>](#QRY+toArgs) ⇒ `Array.<DCT>`
        * [<code>.toString()</code>](#QRY+toString) ⇒ `string`
        * [<code>.toSQL()</code>](#QRY+toSQL) ⇒ `string`
        * [<code>.toPretty()</code>](#QRY+toPretty) ⇒ `string`
    * **[Statics](#statics)**
        * [<code>.test()</code>](#QRY.test) ⇒ `Array.<string>`


* * *

<a name="new_QRY_new"></a>

### <code>new QRY(debug<sup>_opt_</sup>)</code>
Creates an instance of QRY.


| Param | Type | Default | Description |
| --- | :---: | --- | --- |
| **debug** <sup>_opt_</sup> | <code>boolean</code> | <code>false</code> | A flag for Debugging purposes |


* * *

# Statements

<a name="QRY+SLC"></a>

### <code>QRY.SLC()</code> ⇒ <code>this</code>
_Begin a `SELECT` statement_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

* * *

<a name="QRY+INS"></a>

### <code>QRY.INS(table, ...columns<sup>_opt_</sup>)</code> ⇒ <code>this</code>
_Begin a `INSERT` statement_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **table** | <code>string</code> | The table recieving `INSERTS` |
| **...columns** <sup>_opt_</sup> | <code>string</code> | The columns recieving `VALUES` |


* * *

<a name="QRY+UPD"></a>

### <code>QRY.UPD(table, ...options)</code> ⇒ <code>this</code>
_Begin a `UPDATE` statement_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **table** | <code>string</code> | The table recieving `UPDATES` |
| **...options** | <code>string</code> | An optional `identifer` and `database` for the table |


* * *

<a name="QRY+DEL"></a>

### <code>QRY.DEL()</code> ⇒ <code>this</code>
_Begin a `DELETE` statement_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

* * *

# Columns

<a name="QRY+VALUES"></a>

### <code>QRY.VALUES(...values)</code> ⇒ <code>this</code>
_Designate `VALUES` of which to `INSERT`_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **...values** | <code>Array&lt;string&gt;</code> | The `VALUES` lists for each `INSERT` |


* * *

<a name="QRY+SET"></a>

### <code>QRY.SET(sets)</code> ⇒ <code>this</code>
_Designate columns and values of which to `UPDATE`_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **sets** | <code>Object&lt;string,any&gt;</code> | An object of `columns` and the `values` they'll be `SET` to |


* * *

# Tables

<a name="QRY+FROM"></a>

### <code>QRY.FROM(table, identifier<sup>_opt_</sup>, database<sup>_opt_</sup>)</code> ⇒ <code>this</code>
_Designate first table the query pertains to_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **table** | <code>string</code> \| [<code>QRY</code>](#) | The name of the `FROM` table, or a `QRY` object |
| **identifier** <sup>_opt_</sup> | <code>string</code> | The `AS` identifier; if needed |
| **database** <sup>_opt_</sup> | <code>string</code> | The database of this table; if needed |


* * *

<a name="QRY+JOIN"></a>

### <code>QRY.JOIN(kind, table, identifier<sup>_opt_</sup>, on<sup>_opt_</sup>, database<sup>_opt_</sup>)</code> ⇒ <code>this</code>
_Designate any a table to `JOIN` in the query_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **kind** | <code>string</code> | The type of `JOIN` (INNER|LEFT|RIGHT|FULL) |
| **table** | <code>string</code> \| [<code>QRY</code>](#) | The name of the `JOIN` table, or a `QRY` object |
| **identifier** <sup>_opt_</sup> | <code>string</code> | The `AS` identifier; if needed |
| **on** <sup>_opt_</sup> | <code>Object</code> | The `JOIN` condition; if needed |
| **database** <sup>_opt_</sup> | <code>string</code> | The database of this table; if needed |


* * *

<a name="QRY+UNI"></a>

### <code>QRY.UNI(ALL<sup>_opt_</sup>)</code> ⇒ <code>this</code>
_Designate a table `UNION` in the query_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Default | Description |
| --- | :---: | --- | --- |
| **ALL** <sup>_opt_</sup> | <code>boolean</code> | <code>false</code> | If true; this will be `UNION ALL` (removes duplicate) |


* * *

# Clauses

<a name="QRY+WHR"></a>

### <code>QRY.WHR(what<sup>_opt_</sup>, is<sup>_opt_</sup>, to<sup>_opt_</sup>)</code> ⇒ <code>this</code>
_The `WHERE` clause_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **what** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The left side of the clause |
| **is** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| **to** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

<a name="QRY+AND"></a>

### <code>QRY.AND(what<sup>_opt_</sup>, is<sup>_opt_</sup>, to<sup>_opt_</sup>)</code> ⇒ <code>this</code>
_An `AND` clause_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **what** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The left side of the clause |
| **is** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| **to** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

<a name="QRY+OR"></a>

### <code>QRY.OR(what<sup>_opt_</sup>, is<sup>_opt_</sup>, to<sup>_opt_</sup>)</code> ⇒ <code>this</code>
_An `OR` clause_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **what** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The left side of the clause |
| **is** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| **to** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

<a name="QRY+ON"></a>

### <code>QRY.ON(what<sup>_opt_</sup>, is<sup>_opt_</sup>, to<sup>_opt_</sup>)</code> ⇒ <code>this</code>
_An `ON` clause_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **what** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The left side of the clause |
| **is** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The operator to judge the clause by |
| **to** <sup>_opt_</sup> | <code>string</code> \| <code>number</code> | The right side of the clause |


* * *

# Operators

<a name="QRY+IN"></a>

### `QRY.IN` ⇒ <code>this</code>
_An <code>IN(...items)</code> operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+EX"></a>

### `QRY.EX` ⇒ <code>this</code>
_An <code>EXISTS(QRY)</code> operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+EQ"></a>

### `QRY.EQ` ⇒ <code>this</code>
_A `=` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+NE"></a>

### `QRY.NE` ⇒ <code>this</code>
_A `<>` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+GT"></a>

### `QRY.GT` ⇒ <code>this</code>
_A `>` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+LT"></a>

### `QRY.LT` ⇒ <code>this</code>
_A `<` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+GE"></a>

### `QRY.GE` ⇒ <code>this</code>
_A `>=` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+LE"></a>

### `QRY.LE` ⇒ <code>this</code>
_A `<=` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+LK"></a>

### `QRY.LK` ⇒ <code>this</code>
_A `LIKE` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+RX"></a>

### `QRY.RX` ⇒ <code>this</code>
_A `REGEXP` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+RL"></a>

### `QRY.RL` ⇒ <code>this</code>
_A `RLIKE` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+BT"></a>

### `QRY.BT` ⇒ <code>this</code>
_A `BETWEEN` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+IS"></a>

### `QRY.IS` ⇒ <code>this</code>
_A `IS` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

<a name="QRY+NOT"></a>

### `QRY.NOT` ⇒ <code>this</code>
_A `NOT` operator_
* **Kind**: instance property of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain
* **Read only**: true

* * *

# Aggregates

<a name="QRY+GRP"></a>

### <code>QRY.GRP(...columns)</code> ⇒ <code>this</code>
_A `GROUP BY` statement_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **...columns** | <code>string</code> | The columns to `GROUP BY` |


* * *

<a name="QRY+ORD"></a>

### <code>QRY.ORD(...columns)</code> ⇒ <code>this</code>
_An `ORDER BY` statement_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **...columns** | <code>string</code> | The columns to `ORDER BY` |


* * *

# Options

<a name="QRY+LMT"></a>

### <code>QRY.LMT(limit)</code> ⇒ <code>this</code>
_A `LIMIT` for the query_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **limit** | <code>number</code> | The amount to `LIMIT` the query by |


* * *

<a name="QRY+OFS"></a>

### <code>QRY.OFS(offset)</code> ⇒ <code>this</code>
_An `OFFSET` for a `LIMIT`_
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>this</code> - The `QRY` instance chain

| Param | Type | Description |
| --- | :---: | --- |
| **offset** | <code>number</code> | The `OFFSET` to start the `LIMIT` at |


* * *

# Methods

<a name="QRY+toArgs"></a>

### <code>QRY.toArgs()</code> ⇒ <code>Array&lt;DCT&gt;</code>
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>Array&lt;DCT&gt;</code> - The raw arguments used for formatting

* * *

<a name="QRY+toString"></a>

### <code>QRY.toString()</code> ⇒ <code>string</code>
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>string</code> - A formatted query-string

* * *

<a name="QRY+toSQL"></a>

### <code>QRY.toSQL()</code> ⇒ <code>string</code>
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>string</code> - A collapsed query-string

* * *

<a name="QRY+toPretty"></a>

### <code>QRY.toPretty()</code> ⇒ <code>string</code>
* **Kind**: instance method of [<code>QRY</code>](#)
* **Returns**: <code>string</code> - A formatted query-string with color

* * *

# Statics

<a name="QRY.test"></a>

### <code>QRY.test()</code> ⇒ <code>Array&lt;string&gt;</code>
_Yields an `Array` of formatted exmaples_
* **Kind**: static method of [<code>QRY</code>](#)
* **Returns**: <code>Array&lt;string&gt;</code> - An `Array` of formatted exmaples


* * *
