##Firewall

The chat has a firewall there is created so unwanted visitors not can access the chat.
The firewall has not many configuration but has a few.

If you login with a admin account you can type /ban ip [nick] [time]
The server will se you wich to ip ban a user and get the ip from the nick. It will after that say to firewall to ban the ip in [time] after that time the user can access the chat. If time is -1 the ban is never removed from the firewall.

If you want to see all black listet ip you should send the command
> /show ip blacklisted

If you want to se ip the firewall not should handled send the command
> /show ip whitelisted

It will send all ip there is black listet.
To show all ip there is temporary bannet send
> /show ip ban

If you want to see data about a ban send this and you get nearly all data about the ban
> /show ip info [ip]

To delete a ip ban
> /delete ip [ip]

All commands there has with ip ban need to be in a group there allow then to handle the ip ban. Else will error message "Access denid" Be sent. 
A fact is if you try to send command there is showing here will defender catch and tell the firewall to ban you ip in 2 hours. 


The defender will only count the try in 5 minutes and delte all counts there is older end that. If you would play with the ban access get you ip and put it in whit list and you ip will never be banned.


