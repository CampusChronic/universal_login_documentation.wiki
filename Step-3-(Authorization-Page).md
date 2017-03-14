**After a user is authenticated he/she is redirected to the Authorization Page**

![](https://github.com/CampusChronic/universal_login_documentation/blob/master/images/Screen%20Shot%202017-03-06%20at%2010.53.36%20PM%20(2).png)

Now the user has to authorize or cancel the authorization process. 
* If the user cancels then he/she is redirected back to the callback URL and an error message is appended as query string e.g
`https://goshensoftinc.herokuapp.com/oauth2/callback?error=access_denied&error_description=The+user+denied+access+to+your+application`.
* If the user authorizes your website/application to have access to his/her data, then the user get redirected bcak to the callback url, appended to it as a query string is the authorization e.g
`https://goshensoftinc.herokuapp.com/oauth2/callback?code=95a930a0c08197d6cc4e191bee34eeb52f7cdb82`

