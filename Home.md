  # Knight-Swift Logistics Web API

### Swagger 
#### Dev
http://dev.knightlogistics.com/webapi//swagger/ui/index#/


![swager-index](https://user-images.githubusercontent.com/11072932/37144930-8101a61c-22e5-11e8-9c2c-f157bbbd6eaf.png)


Bearer Token-based Authentication is used in retrieving data. The token has to be obtained by calling "/api/user/SignIn" method by providing the parameter in it.
This URL can be accessed via other rest tools also ex: http://dev.knightlogistics.com/webapi/api/User/SignIn and pass parameters to get the token.

![signin](https://user-images.githubusercontent.com/11072932/37146046-a86d7110-22e8-11e8-8e8d-477aefd47ea3.png)

on Submission of the request following result is received.

![signin-result](https://user-images.githubusercontent.com/11072932/37146289-4f66c638-22e9-11e8-9a59-7e56fbc0d7f6.png)

After Getting the token call the API method to get data. for example:http://dev.knightlogistics.com/webapi/api/Mobile/GetMyLoads

![get-my-loads](https://user-images.githubusercontent.com/11072932/37147557-5600b3f6-22ed-11e8-8c13-ec3b11d199fa.png)


