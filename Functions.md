## Javascript functions for posting to game or API

|FUNCTION   |ARGUMENTS   |RETURNS   |
|---|---|---|
|`createNPC()`   |spritename, groupname, health, weapon, damage, speed, mass   |createdNPC as sprite   |
|`updateAttribute()`   |spritename, health, speed, damage   |true, false   |
|`enemyHit()`   |group, weapon   |true, false   |
|`playerHit()`|player, weapon|true, false|
|`loadLeaderboard()`|limit|amount of players with score according to limit|
|`loginUser()`|username, password|userID on success or failCode|
|`deleteAccount()`|id|userID on success or failCode|
|`updateUser()`|id, data|userID and data on success or failCode|
|`getPlayer()`|id|playerInfo on success or failCode|

## PHP API
|METHOD|FUNCTION   |ARGUMENTS   |RETURNS   |
|---|---|---|---|
||`openJSON()`|file|JSON file on success|
||`saveToJSON()`|file, data|true, false|
||`sendJSON()`|message, httpcode|null|
||`getMaxID()`|file||
|POST|`getEntryByID()`|file, id|entry from file|
|POST|`getTopPlayers()`|limit|topPlayers depending on score according to limit|
|POST|`createUser()`|name, email, password|userObject|
|PATCH|`updateUser()`|id, data|userObject with new data|
|POST|`authenticateUser()`|username, passoword|true, false|
|POST|`getNPCSByLevel()`|level|all NPCS with given level|