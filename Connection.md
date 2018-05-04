__Creates a new `MySQL` Connection Pool.__

**Kind**: global class

* **[Connection](#)**
    * [<code>new Connection(settings<sup>_opt_</sup>)</code>](#new_Connection_new)
    * **[Members](#members)**
        * [`.config`](#Connection+config) : [<code>DBConfig</code>](Types#DBConfig)
        * [`.servers`](#Connection+servers) : [<code>DBPool</code>](Types#DBPool)
        * [`.pool`](#Connection+pool) : <code>MySQL.PoolCluster</code>
        * [`.keptAlive`](#Connection+keptAlive) : <code>boolean</code>
    * **[Methods](#methods)**
        * [`.init()`](#Connection+init)
        * [`.ping()`](#Connection+ping)
        * [`.keepAlive()`](#Connection+keepAlive)
        * [`.acquire(success, failure)`](#Connection+acquire)
        * [`.finish()`](#Connection+finish)
        * [`.log(message, err)`](#Connection+log)


* * *

<a name="new_Connection_new"></a>

### <code>new Connection(settings<sup>_opt_</sup>)</code>
_Instantiates a new `Connection` object. It can be configured in the following ways:_
* _Via a `settings` object passed directly to the `Connection` on instantiation._
* _Via the `database.cfg.js` file in the `/config/` folder._
* _If neither are found, `Connection` assumes the **local** `mysql` database on your `server`._

| Param | Type | Default | Description |
| --- | :---: | --- | --- |
| **settings** <sup>_opt_</sup> | [<code>DBSettings</code>](Types#DBSettings) | <code>{}</code> | The database `server` `pool` settings. |

* * *

# Members

<a name="Connection+config"></a>

### `connection.config` : [<code>DBConfig</code>](Types#DBConfig)
_Describes the `global` database `settings`.`Config` object (used for all `pool` servers)._
* **Kind**: instance property of [<code>Connection</code>](#Connection)
* **Read only**: true

* * *

<a name="Connection+servers"></a>

### `connection.servers` : [<code>DBPool</code>](Types#DBPool)
_Describes the collection of DBPool `servers` in `settings`.`Pool`._
* **Kind**: instance property of [<code>Connection</code>](#Connection)
* **Read only**: true

* * *

<a name="Connection+pool"></a>

### `connection.pool` : <code>MySQL.PoolCluster</code>
_A MySQL connection `pool`_
* **Kind**: instance property of [<code>Connection</code>](#Connection)
* **Read only**: true

* * *

<a name="Connection+keptAlive"></a>

### `connection.keptAlive` : <code>boolean</code>
_Whether or not the `Connection` is being kept alive_
* **Kind**: instance property of [<code>Connection</code>](#Connection)
* **Read only**: true

* * *

# Methods

<a name="Connection+init"></a>

### `connection.init()`
_Initiates the Database `pool`._
* **Kind**: instance method of [<code>Connection</code>](#Connection)

* * *

<a name="Connection+ping"></a>

### `connection.ping()`
_Sends a `ping` to the `database`, expecting a response._
* **Kind**: instance method of [<code>Connection</code>](#Connection)

* * *

<a name="Connection+keepAlive"></a>

### `connection.keepAlive()`
_Will continually `ping` the `db` at an interval specified in the `configs`._
* **Kind**: instance method of [<code>Connection</code>](#Connection)

* * *

<a name="Connection+acquire"></a>

### `connection.acquire(success, failure)`
_Aquires a `database` connection from the `pool`._
* **Kind**: instance method of [<code>Connection</code>](#Connection)

| Param | Type | Description |
| --- | :---: | --- |
| **success** | [<code>CBsuccess</code>](Types#CBsuccess) | A `callback` to handle the **MySQL** connection `pool` that was successfully acquired. |
| **failure** | [<code>CBfailure</code>](Types#CBfailure) | A `callback` to handle the failure to aquire a **MySQL** connection `pool`. |


* * *

<a name="Connection+finish"></a>

### `connection.finish()`
_Closes the `database` connection._
* **Kind**: instance method of [<code>Connection</code>](#Connection)

* * *

<a name="Connection+log"></a>

### `connection.log(message, err)`
_Sends out `database` logs._
* **Kind**: instance method of [<code>Connection</code>](#Connection)

| Param | Type | Description |
| --- | :---: | --- |
| **message** | <code>string</code> | On `success`; message is displayed _as-is_. On `error` it's used as a `sprintf`_-style_ template for `err.message`. |
| **err** | <code>Error</code> | An `error` object; if applicable. |


* * *
