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

It is possible to disable automatic reconnection feature by setting `autoreconnect` in the constructor options. Note that options specific to MySQL are set in a fifth parameter, distinct from PDO's options. Example:

```php
$dbh = new MyPDO($dsn, $user, $password, array(), array(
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

The class supports nested transactions transparently, you don't have to do anything.

Internally it uses MySQL's `SAVEPOINT`.

## Hidden password

By default, if an error occurs during the connection, PDO outputs the password in the stack trace like:

    PHP Fatal error:  Uncaught exception 'PDOException' with message 'SQLSTATE[HY000] [1045] Access denied for user 'user'@'localhost' (using password: YES)' in /data/www/your/file.php
    Stack trace:
    #0 /data/www/your/file.php(42): PDO->__construct('mysql:host=loca...', 'user', 'my_password')

This is extremely unsecure. Even if `display_errors` is turned off, the password might still end up in a log file, or elsewhere. To prevent with this behavior, you can pass the password to `MyPDO::construct` in an array. For example:

```php
$dbh = new MyPDO('mysql:host=localhost;dbname=foobar', 'user', ['my_password']);
```

This will effectively replace the password in the stack trace with the keyword `Array`. For example:

    PHP Fatal error:  Uncaught exception 'PDOException' with message 'SQLSTATE[HY000] [1045] Access denied for user 'user'@'localhost' (using password: YES)' in /data/www/your/file.php
    Stack trace:
    #0 /data/www/your/file.php(42): MyPDO->__construct('mysql:host=loca...', 'user', Array)

While not perfect, this workaround is better than having the password showed in clear text.
