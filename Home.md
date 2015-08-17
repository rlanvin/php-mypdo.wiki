## Usage

This class is intented to be a drop-in replacement for PHP's default PDO. There is nothing special to do, just use `MyPDO` class instead of `PDO` and you're good to go.

**Important: MyPDO is designed for MySQL only.**

Below are a few usage and technical notes, should you be interested in how the features work.

## Automatic reconnection

By default, MyPDO will catch any error `2006 MySQL server has gone away` and reconnect silently. In order to do that, it has to force the attribute `PDO::ATTR_ERRMODE` to `PDO::ERRMODE_EXCEPTION`, so if you were not using exceptions before, now is the time to start.

If the connection to MySQL has not been re-established after 3 attempts, the method will abort and the original exception (`PDOException`) will be re-thrown so you can handle it.

Notes:
* Automatic reconnection will **not** be attempted if connection was lost during an active transaction.
* The class keeps track of any `USE` statement, so the upon reconnection, the right database will be selected.
* Automatic reconnection works for prepared statements as well (either real or simulated by PDO), has long as the `MyPDOStatement` class is used (default).

It is possible to disabled automatic reconnection feature by setting `autoreconnect` in the constructor options. Example:

```php
$dbh = new MyPDO($dsn, $user, $password, array(
    'autoreconnect' => false
));
```

## Helper methods

Most methods are chainable, for example you can write `$dbh->disconnect()->connect()->query($sql)`.

| Name | Description |
|------|-------------|
| `disconnect()` | Closes the connection to MySQL. |
| `connect()` | Opens a connection to MySQL with the arguments provided in the constructor. This is done by default when you create a new instance |
| `reconnect()` | Disconnect and reconnect |
| `ping()` | Ping the connection and returns `true` (connected) or `false` (not connected) |
| `getConnectionId()` | Returns MySQL's connection ID or `null` if not connected |

## Nested transactions

The class supports nested transactions transparently. Internally it uses MySQL's `SAVEPOINT`.