
SaidGroups is and OU (folder) in MS Active Directory (AD) that will hold all of our Said teams AD Groups.
The only group that should be named SaidAdmins (unless you change the code) within SaidGroups OU the rest can be anything you like but i suggest calling them Said<Teamname> then add your users into these groups.(nesting groups doesn't work yet).

SaidAdmins is the special group that is the only group in here that you can be in twice, or you will get an error. (Room for improvement) This group gives the users access the administrators web-page. A red link will show in the top bar.

If a user is in No SaidGroup then they will not be able to login. 

No data is deleted yet even from the Admin page, only its database entry is dropped. Manual data removal from the Servers console or SSH will need to be done. (Todo)


