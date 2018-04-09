## Classes

<dl>
<dt><a href="#Connection">Connection</a></dt>
<dd><p>Creates a new <code>MySQL</code> Connection Pool.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#DBConfig">DBConfig</a> : <code>object</code></dt>
<dd><p>Describes the <code>global</code> database <code>settings</code>.<code>Config</code> object (used for all <code>pool</code> servers).</p>
</dd>
<dt><a href="#DBServer">DBServer</a> : <code>object</code></dt>
<dd><p>Describes the connection info for a DB Pool <code>server</code> specified in <code>settings</code>.<code>Pool</code>.</p>
</dd>
</dl>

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


| Param | Type | Description |
| --- | --- | --- |
| [settings] | <code>object</code> | The `database` & `pool` settings. |
| [settings.Config] | [<code>DBConfig</code>](#DBConfig) | The `global` database settings (used for all `pool` servers). |
| [settings.Pool] | [<code>Array.&lt;DBServer&gt;</code>](#DBServer) | A collection of settings that are specific to each `server` in the `pool`. |

<a name="Connection+init"></a>

### connection.init()
Initiates the Database `pool`.

**Kind**: instance method of [<code>Connection</code>](#Connection)  
<a name="Connection+ping"></a>

### connection.ping()
Sends a `ping` to the `database`, expecting a response.

**Kind**: instance method of [<code>Connection</code>](#Connection)  
<a name="Connection+keepAlive"></a>

### connection.keepAlive()
Will continually `ping` the `db` at an interval specified in the `configs`.

**Kind**: instance method of [<code>Connection</code>](#Connection)  
<a name="Connection+acquire"></a>

### connection.acquire(success, failure)
Aquires a `database` connection from the `pool`.

**Kind**: instance method of [<code>Connection</code>](#Connection)  

| Param | Type | Description |
| --- | --- | --- |
| success | <code>function</code> | A `function` to call on successful completeion. |
| failure | <code>function</code> | A `function` to call if it fails to connect. |

<a name="Connection+finish"></a>

### connection.finish()
Closes the `database` connection.

**Kind**: instance method of [<code>Connection</code>](#Connection)  
<a name="Connection+log"></a>

### connection.log(message, err)
Sends out `database` logs.

**Kind**: instance method of [<code>Connection</code>](#Connection)  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | On `success`; message is displayed _as-is_. On `error` it's used as a `sprintf`_-style_ template for `err.message`. |
| err | <code>object</code> | An `error` object; if applicable. |

<a name="DBConfig"></a>

## DBConfig : <code>object</code>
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

<a name="DBServer"></a>

## DBServer : <code>object</code>
Describes the connection info for a DB Pool `server` specified in `settings`.`Pool`.

**Kind**: global typedef  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| [host] | <code>string</code> | <code>&quot;0.0.0.0&quot;</code> | The `address` of the sepcified DB `server`. |
| [user] | <code>string</code> | <code>&quot;root&quot;</code> | The `username` for the sepcified DB `user`. |
| [password] | <code>string</code> |  | The `password` for the sepcified DB `user`. |
