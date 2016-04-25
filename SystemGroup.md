SystemGroup is a system build to do it easy for you to handle access. 
Access is used to control what step a given user is allow to make and must importent whic step the user is not allow to do. 

There is a couple of command you can use to handle the SystemGroup here is the list

Create a group
>/create SystemGroup [name]

Delete a group (you can not delete the group you are in
[to] is the group all members in the group is moved to.
>/delete SystemGroup group [name] [to]

See the access list for a group
>/show SystemGroup access [group]

Append access to system group 
>/append SystemGroup access [name] [access]

Remove access from group
>/delete SystemGroup access [name] [access]

For get a system group id (uses if you want to change default group)
>/get id SystemGroup [name]

The system is put users in default group you canot delte the group so you need to switch the group to another
>/config startGroup [id]

For append member to a group
>/append SystemGroup [nick] [to]

For see members in a group
>/show SystemGroup members [name]
