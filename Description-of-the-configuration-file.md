* `"config"`: name of the instance used to identify this configuration file
* `"api_url"`: url of the backend which will be used to call api eg.: "https://perun-dev.cesnet.cz/oauth/rpc",
* `"isInstanceFaviconContained"`: boolean which tells gui if it should look for configurable favicon, the favicon must be named: "/assets/config/instanceFavicon.ico"
* `"document_title"`: Html Document Title(what will be shown on the tab of the browser eg.: "Perun Web Gui",
* `"supportedLanguages"`: array of languages that is supported(for setting application form, sending emails, setting of notification, ...), default is only "en", values that can be present in this array property: "en", "cs". When you want some new exotic language the gui team needs to be warned.
* `"isDevel"`: boolean which meaning is if the instance is developer instance,
* `"display_warning"` : type: bool, There could be some sort of warning text thats always present on top of the gui
* `"warning_message"` : type: string, text that will be shown on top of the gui
* `"auto_auth_redirect"` : type: bool, default setting is set to true, this config parameter defining if the user after entering the gui will be automatically sended to proxy for autentization, or if set to false, the user will see login screen 
* `"oidc_client"` : necessary information that our gui needs for oidc_client
  *  `"oauth_authority"`: "https://login.cesnet.cz/oidc/",
  *  `"oauth_callback"`: "http://gui-dev.org/api-callback",
  *  `"oauth_client_id"`: "411471d9-5e3d-48bd-9717-25f1fa634d20",
  *  `"oauth_post_logout_redirect_uri"`: "",
  *  `"oauth_redirect_uri"`: "http://gui-dev.org/api-callback",
  *  `"oauth_silent_redirect_uri"`: "http://gui-dev.org/silent-refresh.html",
  *  `"oauth_load_user_info"`: false,
  *  `"oauth_scopes"`: "openid profile perun_api perun_admin",
  *  `"oauth_response_type"`: "id_token token"
      
    

*   `"login_namespace_attributes"`: an array of urns of login attributes on a given instance. These logins are shown in user tables.
*   `"password_namespace_attributes"`: an array of urns of login attributes, which can be changed on a given instance.
*   `"allow_empty_sponsor_namespace"` : type: bool, if the instance support empty sponsor namespace
*   `"member_profile_attributes_friendly_names"` : array of friendly attribute names which will be showed in "Personal info" in the member-overview page
*   `"pwd_reset_base_url"`: url where we are redidecting users for reset password
*   `"skip_oidc"`: boolean for skipping oidc authentication,
*   `"groupNameSecondaryRegex"`: regex that set specification for group name eg.: "^[-a-zA-Z.0-9_ ]+$",
*   `"groupNameErrorMessage"`: configurable error message which user gets if the group name did not fit "groupNameSecondaryRegex"
*   `"footer"`: the footer of admin gui is fully configurable, the structure can be seen in defaulConfig.json
*   `"log_out_enabled"`: if log out is enabled. This allows users to use the logout button.
*   `"profile_label_en"`: the label that is shown in the "more applications" menu
### Next informations are about styling of the new GUI
*   `"logo_padding"`: padding of the logo,
*   `"logo"`: svg image which will be shown on the top of the website on the left corner as an image title of the page
*   `"theme"`: setting colors of the admin gui
### Next properties can and should be defined **only in the instanceConfig.json**
* `"oidc_client"` : 
  * `"filters"`:  filters for proxy which defines which idp can user choose on proxy
    * `"default"`: property where we can specify default idpFilter - for this filter to apply there cant be any queryParameter "idpFilter"
    * `"soc_idp"`: "urn:cesnet:proxyidp:filter:eyJ2ZXIiOiIyIiwiYWxsb3dGZWVkcyI6eyJTb2NpYWxJZFBzIjp7fX19"
* `brandings`: {  
  *  `"gui-dev.org"`: {      
        //this property can contain any config property written above this. This is for setting different configuration + branding to different domains    
     },   
  *  `"example-domain.aai.org"`: {     
       "footer_support_mail": "idm@mail.muni.cz"    
     }    
   }   