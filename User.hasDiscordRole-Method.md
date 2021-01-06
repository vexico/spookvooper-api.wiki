#### Class: [User](https://github.com/vexico/spookvooper-api/wiki/User-Class)

Determines if a user has a Discord role in the [SpookVooper Discord server](https://discord.gg/spookvooper).

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Role | string | | The role's name |

## Returns
**Boolean**  
A boolean determining whether the user has the role.

## Example
```js
const user = new User('u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf')
console.log(user.hasDiscordRole('Supporter')) // true
```