Represents a user entity.

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Config | [ConfigUser](https://github.com/vexico/spookvooper-api/wiki/Interface.ConfigUser) |

## Properties
- [apikey](https://github.com/vexico/spookvooper-api/wiki/User.apikey-Property)  
- [svid](https://github.com/vexico/spookvooper-api/wiki/User.svid-Property)  

## Methods
- [buyStock](https://github.com/vexico/spookvooper-api/wiki/User.buyStock-Method)  
- [cancelOffer](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Method)  
- [getBalance](https://github.com/vexico/spookvooper-api/wiki/User.getBalance-Method)  
- [getDaysSinceLastMove](https://github.com/vexico/spookvooper-api/wiki/User.getDaysSinceLastMove-Method)  
- [getDiscordRoles](https://github.com/vexico/spookvooper-api/wiki/User.getDiscordRoles-Method)   
- [getStockOffers](https://github.com/vexico/spookvooper-api/wiki/User.getStockOffers-Method)   
- [getUser](https://github.com/vexico/spookvooper-api/wiki/User.getUser-Method)  
- [getUsername](https://github.com/vexico/spookvooper-api/wiki/User.sendUsername-Method)  
- [hasDiscordRole](https://github.com/vexico/spookvooper-api/wiki/User.hasDiscordRole-Method)  
- [hasFossPp](https://github.com/vexico/spookvooper-api/wiki/User.hasFossPp-Method)  
- [sellStock](https://github.com/vexico/spookvooper-api/wiki/User.sellStock-Method) 
- [sendCredits](https://github.com/vexico/spookvooper-api/wiki/User.sendCredits-Method)

## Example
```js
import { User } from '@vexico/spookvooperapi'
const user = new User({ svid: 'u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf' })

console.log(user.getUsername()) // 'brendanlane'
console.log(user.svid) // 'u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf'
```