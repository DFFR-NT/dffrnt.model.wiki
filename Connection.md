## Contents

> 1. [Classes](#classes)
>    > 1. _[Connection](#connection) –– Creates a new `MySQL` Connection Pool._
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

* * *

# Classes

<a name="Connection"></a>

## Connection
Creates a new `MySQL` Connection Pool.

**Kind**: global class

* [Connection](#Connection)
    * [`new Connection([settings])`](#new_Connection_new)
    * Members
        * [`.config`](#Connection+config) : [<code>DBConfig</code>](#DBConfig)
        * [`.servers`](#Connection+servers) : [<code>DBPool</code>](#DBPool)
        * [`.pool`](#Connection+pool) : <code>MySQL.PoolCluster</code>
        * [`.keptAlive`](#Connection+keptAlive) : <code>boolean</code>
    * Methods
        * [`.init()`](#Connection+init)
        * [`.ping()`](#Connection+ping)
        * [`.keepAlive()`](#Connection+keepAlive)
        * [`.acquire(success, failure)`](#Connection+acquire)
        * [`.finish()`](#Connection+finish)
        * [`.log(message, err)`](#Connection+log)


* * *

<a name="new_Connection_new"></a>

### `new Connection([settings])`
Instantiates a new `Connection` object. It can be configured in the following ways:
* Via a `settings` object passed directly to the `Connection` on instantiation.
* Via the `database.cfg.js` file in the `/config/` folder.
* If neither are found, `Connection` assumes the **local** `mysql` database on your `server`.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [settings] | [<code>DBSettings</code>](#DBSettings) | <code>{}</code> | The database `server` `pool` settings. |


* * *

## Members

<a name="Connection+config"></a>

### `connection.config` : [<code>DBConfig</code>](#DBConfig)
Describes the `global` database `settings`.`Config` object (used for all `pool` servers).

**Kind**: instance property of [<code>Connection</code>](#Connection)
**Read only**: true

* * *

<a name="Connection+servers"></a>

### `connection.servers` : [<code>DBPool</code>](#DBPool)
Describes the collection of DBPool `servers` in `settings`.`Pool`.

**Kind**: instance property of [<code>Connection</code>](#Connection)
**Read only**: true

* * *

<a name="Connection+pool"></a>

### `connection.pool` : <code>MySQL.PoolCluster</code>
A MySQL connection `pool`

**Kind**: instance property of [<code>Connection</code>](#Connection)
**Read only**: true

* * *

<a name="Connection+keptAlive"></a>

### `connection.keptAlive` : <code>boolean</code>
Whether or not the `Connection` is being kept alive

**Kind**: instance property of [<code>Connection</code>](#Connection)
**Read only**: true

* * *

## Methods

<a name="Connection+init"></a>

### `connection.init()`
Initiates the Database `pool`.

**Kind**: instance method of [<code>Connection</code>](#Connection)

* * *

<a name="Connection+ping"></a>

### `connection.ping()`
Sends a `ping` to the `database`, expecting a response.

**Kind**: instance method of [<code>Connection</code>](#Connection)

* * *

<a name="Connection+keepAlive"></a>

### `connection.keepAlive()`
Will continually `ping` the `db` at an interval specified in the `configs`.

**Kind**: instance method of [<code>Connection</code>](#Connection)

* * *

<a name="Connection+acquire"></a>

### `connection.acquire(success, failure)`
Aquires a `database` connection from the `pool`.

**Kind**: instance method of [<code>Connection</code>](#Connection)

| Param | Type | Description |
| --- | --- | --- |
| success | [<code>CBsuccess</code>](#CBsuccess) | A `callback` to handle the **MySQL** connection `pool` that was successfully acquired. |
| failure | [<code>CBfailure</code>](#CBfailure) | A `callback` to handle the failure to aquire a **MySQL** connection `pool`. |


* * *

<a name="Connection+finish"></a>

### `connection.finish()`
Closes the `database` connection.

**Kind**: instance method of [<code>Connection</code>](#Connection)

* * *

<a name="Connection+log"></a>

### `connection.log(message, err)`
Sends out `database` logs.

**Kind**: instance method of [<code>Connection</code>](#Connection)

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | On `success`; message is displayed _as-is_. On `error` it's used as a `sprintf`_-style_ template for `err.message`. |
| err | <code>Error</code> | An `error` object; if applicable. |
