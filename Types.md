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
_Describes the `global` database `server` settings. It can be configured in the following ways:_
* _Via a `settings` object passed directly to the `Connection` on instantiation._
* _Via the `database.cfg.js` file in the `/config/` folder._
* _If neither are found, `Connection` assumes the **local** `mysql` database on your `server`._

**Kind**: global mixin

**Properties**

| Name | Type | Description |
| --- | :---: | --- |
| **Config** <sup>_opt_</sup> | [<code>DBConfig</code>](#DBConfig) | The `global` database settings (used for all `pool` servers). |
| **Pool** <sup>_opt_</sup> | [<code>DBPool</code>](#DBPool) | A collection of settings that are specific to each `server` in the `pool`. |


* * *

# TypeDefs

<a name="DBConfig"></a>

## `DBConfig` : <code>object</code>
_Describes the `global` database `settings`.`Config` object (used for all `pool` servers)._

**Kind**: global typedef

**Properties**

| Name | Type | Default | Description |
| --- | :---: | --- | --- |
| **database** <sup>_opt_</sup> | <code>string</code> | <code>&quot;mysql&quot;</code> | The name of the `database`. |
| **user** <sup>_opt_</sup> | <code>string</code> | <code>&quot;root&quot;</code> | Your **MySQL** `username`. |
| **password** <sup>_opt_</sup> | <code>string</code> | <code>&quot;&quot;</code> | The `password` for the sepcified DB `user`. |
| **connectionLimit** <sup>_opt_</sup> | <code>number</code> | <code>100</code> | The maximum amount of `connections` that can be created. |
| **multipleStatements** <sup>_opt_</sup> | <code>boolean</code> | <code>false</code> | If `true`, will allow multiple `statements` in one `query`. |
| **debug** <sup>_opt_</sup> | <code>boolean</code> | <code>false</code> | If `true`, will print detailed `logs` to the console. |
| **keepAlive** <sup>_opt_</sup> | <code>number</code> | <code>300000</code> | The interval (_in ms_) at which a `ping` will be sent to the `database`. |


* * *

<a name="DBServer"></a>

## `DBServer` : <code>object</code>
_Describes the connection info for a DB Pool `server` specified in `settings`.`Pool`._

**Kind**: global typedef

**Properties**

| Name | Type | Default | Description |
| --- | :---: | --- | --- |
| **host** <sup>_opt_</sup> | <code>string</code> | <code>&quot;0.0.0.0&quot;</code> | The `address` of the sepcified DB `server`. |
| **user** <sup>_opt_</sup> | <code>string</code> | <code>&quot;root&quot;</code> | The `username` for the sepcified DB `user`. |
| **password** <sup>_opt_</sup> | <code>string</code> | <code>&quot;&quot;</code> | The `password` for the sepcified DB `user`. |


* * *

<a name="DBPool"></a>

## `DBPool` : <code>Object.&lt;string, DBServer&gt;</code>
_Describes the collection of DBPool `servers` in `settings`.`Pool`._

**Kind**: global typedef

* * *

<a name="QModifier"></a>

## `QModifier` : <code>object</code>
_Options for `FROM|JOIN` statements_

**Kind**: global typedef

**Properties**

| Name | Type | Default | Description |
| --- | :---: | --- | --- |
| **DB** <sup>_opt_</sup> | <code>string</code> | <code>&quot;&quot;</code> | The database of this table; if needed |
| **AS** <sup>_opt_</sup> | <code>string</code> | <code>&quot;&quot;</code> | The `AS` identifier; if needed |
| **CLS** <sup>_opt_</sup> | <code>string</code> | <code>&quot;&quot;</code> | The `JOIN` condition; if needed |


* * *

<a name="TFilter"></a>

## `TFilter` : <code>object</code>
_An object used to filter a delimited string based on a `RegExp` pattern._

**Kind**: global typedef

**Properties**

| Name | Type | Default | Description |
| --- | :---: | --- | --- |
| **split** <sup>_opt_</sup> | <code>string</code> | <code>&quot;','&quot;</code> | The character(s) the string is delimited with |
| **match** <sup>_opt_</sup> | <code>RegExp</code> | <code>&quot;/.*/g&quot;</code> | The `RegExp` pattern to filter the strings |
| **equals** <sup>_opt_</sup> | <code>boolean</code> | <code>true</code> | If `false`, returns non-matching strings |
| **join** <sup>_opt_</sup> | <code>string</code> | <code>&quot;','&quot;</code> | The character(s) the string is rejoined with |


* * *

<a name="TCoalesce"></a>

## `TCoalesce` : <code>object</code>
_An array of `coalesce` objects that will trickle down to the matching index of the `converters`_

**Kind**: global typedef

**Properties**

| Name | Type | Default | Description |
| --- | :---: | --- | --- |
| **none** <sup>_opt_</sup> | <code>string</code> | <code>&quot;&quot;</code> | The string to use if the value is `null` |
| **add** <sup>_opt_</sup> | <code>string</code> | <code>&quot;&quot;</code> | A string to append to the value |
| **insert** <sup>_opt_</sup> | <code>string</code> | <code>&quot;&quot;</code> | A `sprintf` templatethat the value will be placed into |


* * *

# Callbacks

<a name="CBsuccess"></a>

## `CBsuccess` : <code>function</code>
_A `callback` to handle the **MySQL** connection `pool` that was successfully acquired._

**Kind**: global typedef

**Properties**

| Name | Type | Description |
| --- | :---: | --- |
| **con** | <code>PoolConnection</code> | The **MySQL** `connection` |


* * *

<a name="CBfailure"></a>

## `CBfailure` : <code>function</code>
_A `callback` to handle the failure to aquire a **MySQL** connection `pool`._

**Kind**: global typedef

**Properties**

| Name | Type | Description |
| --- | :---: | --- |
| **err** | <code>Error</code> | An `error` object describing the failure |


* * *

<a name="CBConvert"></a>

## `CBConvert` : <code>function</code>
_A `callback` to handle an custom transformations for each filter._

**Kind**: global typedef

* * *