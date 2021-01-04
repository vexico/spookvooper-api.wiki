##### Class: [Group](https://github.com/vexico/spookvooper-api/wiki/Group-Class)

Gets an array of the SVIDs of the users in a group.

## Returns
**Array\<String>**  
An array of the group's members' SVIDs.

## Example
```js
const group = new Group('g-afe31e8b-c53a-41c8-94db-69fb9c15118a')
group.getGroupMember() // returns https://api.spookvooper.com/group/getGroupMembers?svid=g-afe31e8b-c53a-41c8-94db-69fb9c15118a
```