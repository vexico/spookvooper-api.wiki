##### Class: [User](https://github.com/vexico/spookvooper-api/wiki/User-Class)

All discord roles the user has in the [SpookVooper Discord server](https://discord.gg/spookvooper)

## Returns
**Array\<Dictionary>**  
The names and Discord role ID of the roles the user has.

## Example
```js
const user = new User('u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf')
user.getDiscordRoles() // returns https://api.spookvooper.com/user/getDiscordRoles?svid=u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf
```