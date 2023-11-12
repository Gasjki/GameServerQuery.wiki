### Note
If you are here, it means that you already followed all the steps described under chapter [I. How to install this script?](https://github.com/Gasjki/GameServerQuery/wiki/I.-How-to-install-this-script%3F). Otherwise, I recommend you to start there with the tutorial.

### Examples

1. Creating new GameServerQuery instance and using it with default configuration - Query one server:

```php
use GameServerQuery\GameServerQuery;
use GameServerQuery\Protocol\Games\Source\CounterStrikeGlobalOffensiveProtocol;

$gameServerQuery = new GameServerQuery\GameServerQuery();
$gameServerQuery->server(new CounterStrikeGlobalOffensiveProtocol, 'IP address', 27015, 27016));
$response = $gameServerQuery->process();

var_dump($response);
```

2. Creating new GameServerQuery instance and using it with default configuration - Query multiple servers:

```php
use GameServerQuery\GameServerQuery;
use GameServerQuery\Protocol\Games\Source\CounterStrikeGlobalOffensiveProtocol;
use GameServerQuery\Protocol\Games\Source\ConanExilesProtocol;

$servers = [
    new CounterStrikeGlobalOffensiveProtocol, 'IP address', 27015, 27016),
    new ConanExilesProtocol, 'IP address2', 27015, 27017),
];

$gameServerQuery = new GameServerQuery\GameServerQuery();
$gameServerQuery->server(...$servers);
$response = $gameServerQuery->process();

var_dump($response);
```