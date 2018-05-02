## Contents

> 1. [Mixins](#mixins)
>    > 1. _[DBSettings](#dbsettings) : **`object`**_
>    >    * Describes the `global` database `server` settings.
> 1. [TypeDefs](#typedefs)
>    > 1. _[DBConfig](#dbconfig) : **`object`**_
>    >    * Describes the `global` database `settings`.`Config` object (_used for all `pool` servers_).
>    > 1. _[DBServer](#dbserver) : **`object`**_
>    >    * Describes the connection info for a DB Pool `server` specified in `settings`.`Pool`.
>    > 1. _[QModifier](#qmodifier) : **`object`**_
>    >    * Options for `FROM|JOIN` statements
>    > 1. _[TFilter](#tfilter) : **`object`**_
>    >    * An object used to filter a delimited string based on a `RegExp` pattern.
>    > 1. _[TCoalesce](#tcoalesce) : **`object`**_
>    >    * An array of `coalesce` objects that will trickle down to the matching index of the `converters`
> 1. [Callbacks](#callbacks)
>    > 1. _[CBsuccess](#cbsuccess) : **`callback `**_
>    >    * A `callback` to handle the **MySQL** connection `pool` that was successfully acquired.
>    > 1. _[CBfailure](#cbfailure) : **`callback`**_
>    >    * A `callback` to handle the failure to aquire a **MySQL** connection `pool`.
>    > 1. _[CBConvert](#cbconvert) : **`callback`**_
>    >    * A `callback` to handle an custom transformations for each filter.


* * *

# Mixins

<a name="DBSettings"></a>

## `DBSettings` : <code>object</code>
Describes the `global` database `server` settings. It can be configured in the following ways:
* Via a `settings` object passed directly to the `Connection` on instantiation.
* Via the `database.cfg.js` file in the `/config/` folder.
* If neither are found, `Connection` assumes the **local** `mysql` database on your `server`.

**Kind**: global mixin
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [Config] | [<code>DBConfig</code>](#DBConfig) | The `global` database settings (used for all `pool` servers). |
| [Pool] | [<code>DBPool</code>](#DBPool) | A collection of settings that are specific to each `server` in the `pool`. |


* * *

# TypeDefs

<a name="DBConfig"></a>

## `DBConfig` : <code>object</code>
Describes the `global` database `settings`.`Config` object (used for all `pool` servers).

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [database] | <code>string</code> | <code>&quot;mysql&quot;</code> | The name of the `database`. |
| [user] | <code>string</code> | <code>&quot;root&quot;</code> | Your **MySQL** `username`. |
| [password] | <code>string</code> |  | The `password` for the sepcified DB `user`. |
| [connectionLimit] | <code>number</code> | <code>100</code> | The maximum amount of `connections` that can be created. |
| [multipleStatements] | <code>boolean</code> | <code>false</code> | If `true`, will allow multiple `statements` in one `query`. |
| [debug] | <code>boolean</code> | <code>false</code> | If `true`, will print detailed `logs` to the console. |
| [keepAlive] | <code>number</code> | <code>300000</code> | The interval (_in ms_) at which a `ping` will be sent to the `database`. |


* * *

<a name="DBServer"></a>

## `DBServer` : <code>object</code>
Describes the connection info for a DB Pool `server` specified in `settings`.`Pool`.

**Kind**: global typedef
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [host] | <code>string</code> | <code>&quot;0.0.0.0&quot;</code> | The `address` of the sepcified DB `server`. |
| [user] | <code>string</code> | <code>&quot;root&quot;</code> | The `username` for the sepcified DB `user`. |
| [password] | <code>string</code> |  | The `password` for the sepcified DB `user`. |


* * *

<a name="DBPool"></a>

## `DBPool` : <code>Object.&lt;string, DBServer&gt;</code>
Describes the collection of DBPool `servers` in `settings`.`Pool`.

**Kind**: global typedef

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

# Callbacks

<a name="CBsuccess"></a>

## `CBsuccess` : <code>function</code>
A `callback` to handle the **MySQL** connection `pool` that was successfully acquired.

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| con | <code>PoolConnection</code> | The **MySQL** `connection` |


* * *

<a name="CBfailure"></a>

## `CBfailure` : <code>function</code>
A `callback` to handle the failure to aquire a **MySQL** connection `pool`.

**Kind**: global typedef
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| err | <code>Error</code> | An `error` object describing the failure |


* * *

<a name="CBConvert"></a>

## `CBConvert` : <code>function</code>
A `callback` to handle an custom transformations for each filter.

**Kind**: global typedef

* * *