# how to secure variables:  
to secure a project, (yes it will be per project because that way I don't need to add a login system to the cloud variable server)  
it needs to have a few cloud variables with specific names. here is the list:  
* `_____PRIVATE_API_SERVER_THIS_PROJECT_OWNER_USER_ID_FOR_MAKING_API_KEYS`: set this to your user id.  
* `_____PRIVATE_API_SERVER_THIS_PROJECT_VARS_READABLE_IN_API`: if API users can read variables from your project **without a key**. set to 0 for false, 1 for true.  
* `_____PRIVATE_API_SERVER_THIS_PROJECT_VARS_WRITEABLE_IN_API`: if API users can set variables in your project **without a key**. set to 0 for false, 1 for true.  

you can get your user cookie id by going to:  
`http://<server ip/server domain name>/get_user_id/`
(unfinished, I'll add more text later once I finish making the system)