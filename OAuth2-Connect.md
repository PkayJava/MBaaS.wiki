Popup or Redirect to the following address and your own configuration parameter.

* http://pkayjava.ddns.net:9080/mbaas-server/web/oauth2/authorize

***

* client_id=9d1be831-d3f1-406a-ba17-14d4e7e0c7a6
* response_type=code
* state=c47c4172-0192-4206-b776-e7ca2d4b0345
* scope=
* redirect_uri=http%3A%2F%2Fpkayjava.ddns.net%3A9080%2Fmbaas-server%2Fweb%2Foauth2%2Fcode

***

* client_id : your client id that you it from web administration
* response_type : it is always code
* state : it is a random uuid for transaction locking, you need to generate one for every login.
* scope : it is user's attribute that you would like to access
* redirect_uri : your website link, server will redirect back to this link with code, after your approved everything

***

You need to post 

http://pkayjava.ddns.net:9080/mbaas-server/api/oauth2/authorize

* client_id : your client id, you can get it from web administrator
* client_secret : your client secret, you can get it from web administrator
* grant_type : it is always authorization_code
* redirect_uri : optional.
* code : the code that you get from the first request.