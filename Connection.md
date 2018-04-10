## Contents

> 1. [Classes](#classes)
>    > 1. _[Connection](#connection)_
>    >    * Creates a new `MySQL` Connection Pool.
> 1. [TypeDefs](#typedefs)
>    > 1. _[DBConfig](#dbconfig) : **`object`**_
>    >    * Describes the `global` database `settings`.`Config` object (used for all `pool` servers).
>    > 1. _[DBServer](#dbserver) : **`object`**_
>    >    * Describes the connection info for a DB Pool `server` specified in `settings`.`Pool`.
>    > 1. _[CBsuccess](#cbsuccess) : **`function`**_
>    >    * A `callback` to handle the **MySQL** connection `pool` that was successfully acquired.
>    > 1. _[CBfailure](#cbfailure) : **`function`**_
>    >    * A `callback` to handle the failure to aquire a **MySQL** connection `pool`.

***

# Classes

<a name="Connection"></a>

## Connection
Creates a new `MySQL` Connection Pool.

**Kind**: global class  

* [Connection](#Connection)
    * [new Connection([settings])](#new_Connection_new)
    * [.init()](#Connection+init)
    * [.ping()](#Connection+ping)
    * [.keepAlive()](#Connection+keepAlive)
    * [.acquire(success, failure)](#Connection+acquire)
    * [.finish()](#Connection+finish)
    * [.log(message, err)](#Connection+log)

<a name="new_Connection_new"></a>

### new Connection([settings])
Instantiates a new `Connection` object. It can be configured in the following ways:
* Via a `settings` object passed directly to the `Connection` on instantiation.
* Via the `database.cfg.js` file in the `/config/` folder.
* If neither are found, `Connection` assumes the **local** `mysql` database on your `server`.


| Param | Type | Attributes | Description |
| --- | :---: | :---: | --- |
| settings | `object` | `<optional>` | The `database` & `pool` settings. |
| settings.Config | [`DBConfig`](#DBConfig) | `<optional>` | The `global` database settings (used for all `pool` servers). |
| settings.Pool | [`Array.<DBServer>`](#DBServer) | `<optional>` | A collection of settings that are specific to each `server` in the `pool`. |

<a name="Connection+init"></a>

### connection.init()
Initiates the Database `pool`.

**Kind**: instance method of [`Connection`](#Connection)  
<a name="Connection+ping"></a>

### connection.ping()
Sends a `ping` to the `database`, expecting a response.

**Kind**: instance method of [`Connection`](#Connection)  
<a name="Connection+keepAlive"></a>

### connection.keepAlive()
Will continually `ping` the `db` at an interval specified in the `configs`.

**Kind**: instance method of [`Connection`](#Connection)  
<a name="Connection+acquire"></a>

### connection.acquire(success, failure)
Aquires a `database` connection from the `pool`.

**Kind**: instance method of [`Connection`](#Connection)  

| Param | Type | Description |
| --- | :---: | --- |
| success | [`CBsuccess`](#CBsuccess) | A `callback` to handle the **MySQL** connection `pool` that was successfully acquired. |
| failure | [`CBfailure`](#CBfailure) | A `callback` to handle the failure to aquire a **MySQL** connection `pool`. |

<a name="Connection+finish"></a>

### connection.finish()
Closes the `database` connection.

**Kind**: instance method of [`Connection`](#Connection)  
<a name="Connection+log"></a>

### connection.log(message, err)
Sends out `database` logs.

**Kind**: instance method of [`Connection`](#Connection)  

| Param | Type | Description |
| --- | :---: | --- |
| message | `string` | On `success`; message is displayed _as-is_. On `error` it's used as a `sprintf`_-style_ template for `err.message`. |
| err | `object` | An `error` object; if applicable. |

***

# TypeDefs

<a name="DBConfig"></a>

## DBConfig : `object`
Describes the `global` database `settings`.`Config` object (used for all `pool` servers).

**Kind**: global typedef  
**Properties**

| Name | Type | Attributes |Default | Description |
| --- | :---: | :---: | --- | --- |
| database | `string` | `<optional>` |`"mysql"` | The name of the `database`. |
| user | `string` | `<optional>` |`"root"` | Your **MySQL** `username`. |
| password | `string` | `<optional>` |`""` | The `password` for the sepcified DB `user`. |
| connectionLimit | `number` | `<optional>` |`100` | The maximum amount of `connections` that can be created. |
| multipleStatements | `boolean` | `<optional>` |`false` | If `true`, will allow multiple `statements` in one `query`. |
| debug | `boolean` | `<optional>` |`false` | If `true`, will print detailed `logs` to the console. |
| keepAlive | `number` | `<optional>` |`300000` | The interval (_in ms_) at which a `ping` will be sent to the `database`. |

<a name="DBServer"></a>

## DBServer : `object`
Describes the connection info for a DB Pool `server` specified in `settings`.`Pool`.

**Kind**: global typedef  
**Properties**

| Name | Type | Attributes |Default | Description |
| --- | :---: | :---: | --- | --- |
| host | `string` | `<optional>` | `"0.0.0.0"` | The `address` of the sepcified DB `server`. |
| user | `string` | `<optional>` | `"root"` | The `username` for the sepcified DB `user`. |
| password | `string` | `<optional>` | `""` | The `password` for the sepcified DB `user`. |

<a name="CBsuccess"></a>

## CBsuccess : `function`
A `callback` to handle the **MySQL** connection `pool` that was successfully acquired.

**Kind**: global typedef  

| Param | Type | Description |
| --- | :---: | --- |
| con | `mysql.Connection` | The **MySQL** `connection` |

<a name="CBfailure"></a>

## CBfailure : `function`
A `callback` to handle the failure to aquire a **MySQL** connection `pool`.

**Kind**: global typedef  

| Param | Type | Description |
| --- | :---: | --- |
| err | `error` | An `error` object describing the failure |
