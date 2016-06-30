UserGroup is a system build to do it easy for you to handle access. 
Access is used to control what step a given user is allow to make and must impotent which step the user is not allow to do. 

There is a couple of command you can use to handle the UserGroup here is the list

Create a group
>/create UserGroup [name]

Delete a group (you can not delete the group you are in
[to] is the group all members in the group is moved to.
>/delete UserGroup group [name] [to]

See the access list for a group
>/show UserGroup access [group]

Append access to system group 
>/append UserGroup access [name] [access]

Remove access from group
>/delete UserGroup access [name] [access]

For get a system group id (uses if you want to change default group)
>/get id UserGroup [name]

The system is put users in default group you cant delete the group so you need to switch the group to another
>/config startGroup [id]

For append member to a group
>/append UserGroup [nick] [to]

For see members in a group
>/show UserGroup members [name]
