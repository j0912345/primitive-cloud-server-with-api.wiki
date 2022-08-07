# basic setup:
1. follow the install instructions from [here](https://github.com/SheepTester/primitive-cloud-server), just make sure to run: `git clone 
 https://github.com/j0912345/primitive-cloud-server-with-api.git`  
(or `git clone https://github.com/j0912345/primitive-cloud-server-with-api` if that doesn't work)  
instead of: `git clone https://github.com/SheepTester/primitive-cloud-server.git`
2. find a way to make websocket requests with whatever programming lang you're going to be using to talk to the API. **NOT HTTP(S) REQUESTS!**
3. get a packaged scratch project that uses your cloud server. (should be covered in step 1).
# using the API:
### **make sure the cloud server is running while you play with the API!!!!**  
  

for python users, you can use this:  
https://github.com/j0912345/primitive-cloud-server-with-api/blob/master/github_docs/server_req.py  
just call the hand_shake() function and give it the project id.  
the get_var() function also needs the name of the variable you want to get.  
  
(don't worry, I remembered to add the "☁ " prefix when looking up variables in **the API it's self, not the python implementation**)
  
### for everyone else not using python here are the details:
### breakdown of a request:
* it needs to be json
* it needs a "method" key. the value under this key must be one of the following depending on what you want to do.  
(also, these will get secured in the future. mainly deleting, setting, and renaming variables.)
    * delete: delete a variable from the project. **#1 priority in the NEEDS TO BE SECURED NOW list, you won't have long to exploit this.**  
    args:
        * name: the name of the variable to delete.
        * project. this is set when you do the handshake (I think, in the future the API will probably use the api.del.var method once I create it)
  
  
    * set: set a cloud variable in the project. **#2 priority in the NEEDS TO BE SECURED NOW list, you won't have long to exploit this.**
    args:
        * name: the name of the variable to set.
        * project. this is set when you do the handshake (I think, in the future the API will probably use the api.set.var method once I create it)
    * api.get.var: get a cloud variable in the project with the id <project_id> (see args)
    args:
        * name: the name of the cloud variable to get.
        * project_id: the id of the project which has the cloud variable you want to get.  
  
(not finished yet, I'll add more later)