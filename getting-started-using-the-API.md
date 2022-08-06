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
  
for everyone else, I'll explain how to do this after I'm done eating and have time to finish writing this