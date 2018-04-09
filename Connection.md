## Constants

<dl>
<dt><a href="#Database">Database</a></dt>
<dd><p>These are <code>configs</code> the <code>Connection</code> instance will use. They can be set in <code>/config/database.cfg.js</code>.</p>
</dd>
</dl>

## Classes

<dl>
<dt><a href="#Connection">Connection</a></dt>
<dd><p>Creates a new <code>MySQL</code> Connection Pool.</p>
</dd>
</dl>

## Database
These are `configs` the `Connection` instance will use. They can be set in `/config/database.cfg.js`.

**Kind**: global constant  
**Properties**

| Name | Type | Description |
| --- | :---: | --- |
| Config | <code>object</code> | The non-`pool`-specific configs |
| Config.user | <code>string</code> | Your **MySQL** `username` |
| Config.database | <code>string</code> | The name of the `database` |
| Config.connectionLimit | <code>number</code> | The maximum amount of `connections` that can be created |
| Config.multipleStatements | <code>boolean</code> | If `true`, will allow multiple `statements` in one `query` |
| Config.debug | <code>boolean</code> | If `true`, will print detailed `logs` to the console |
| Config.keepAlive | <code>number</code> | The interval at which a `ping` will be sent to the `database` |
| Pool | <code>object</code> | The `pool`-specific configs |
| Pool.[name] | <code>number</code> | A specific `pool`, denoted by the `[name]` you specify |
| Pool.[name].host | <code>number</code> | The `host-address`  for the sepcified `pool` |
| Pool.[name].password | <code>number</code> | The `password` for the sepcified `pool` |

<a name="Connection"></a>

## Connection
Creates a new `MySQL` Connection Pool.

**Kind**: global class  

* [Connection](#Connection)
    * [new Connection()](#new_Connection_new)
    * [.init()](#Connection+init)
    * [.ping()](#Connection+ping)
    * [.keepAlive()](#Connection+keepAlive)
    * [.acquire(success, failure)](#Connection+acquire)
    * [.finish()](#Connection+finish)

<a name="new_Connection_new"></a>

### new Connection()
Instantiates a new `Connection` object

<a name="Connection+init"></a>

### connection.init()
Initiates the `Database Pool`

**Kind**: instance method of [<code>Connection</code>](#Connection)  
<a name="Connection+ping"></a>

### connection.ping()
Sends a `ping` to the `database`, expecting a response

**Kind**: instance method of [<code>Connection</code>](#Connection)  
<a name="Connection+keepAlive"></a>

### connection.keepAlive()
Will continually `ping` the `db` at an interval specified in the `configs`

**Kind**: instance method of [<code>Connection</code>](#Connection)  
<a name="Connection+acquire"></a>

### connection.acquire(success, failure)
Aquires a `database` connection from the `pool`

**Kind**: instance method of [<code>Connection</code>](#Connection)  

| Param | Type | Description |
| --- | --- | --- |
| success | <code>function</code> | A `function` to call on successful completeion |
| failure | <code>function</code> | A `function` to call if it fails to connect |

<a name="Connection+finish"></a>

### connection.finish()
Closes the `database` connection

**Kind**: instance method of [<code>Connection</code>](#Connection)  
<a name="Database"></a>
