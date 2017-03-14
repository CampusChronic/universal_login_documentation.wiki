#### As a developer who wants to make use of Universal Login, you need to place a link on your website. The link, the link will look like this 
`http://deals4meals.com/authorize/user_login?response_type=code&client_id=a518d648aa2fb1ad&redirect_uri=https%3A%2F%2Fgoshensoftinc.herokuapp.com%2Foauth2%2Fcallback`

Let's break down the different section of the link
* http://deals4meals.com/authorize/user_login : This is the User Authentication Endpoint
* response_type=code : This is a query parameter needed to let the API know we are expecting an Authorization Code
* client_id=a518d648aa2fb1ad : This is available from the developers tab of the business dashboard at campus credit, this is needed to know which business site the user is coming from
redirect_uri=https%3A%2F%2Fgoshensoftinc.herokuapp.com%2Foauth2%2Fcallback : This is the Redirect URI which is url encoded here.

When user clicks on this link, he/she get redirected here 
![](https://github.com/CampusChronic/universal_login_documentation/blob/master/images/Screen%20Shot%202017-03-14%20at%209.36.25%20PM.png)

The authenticate with their deals4meals email and password

