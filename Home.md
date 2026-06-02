Sonarqube configuration[¶](https://zelda.nn-group.com/docs/nn/blueriq/technical-engineering/sonarqube-configuration/#sonarqube-configuration)
SSO[¶](https://zelda.nn-group.com/docs/nn/blueriq/technical-engineering/sonarqube-configuration/#sso)

Prerequisites[¶](https://zelda.nn-group.com/docs/nn/blueriq/technical-engineering/sonarqube-configuration/#prerequisites)

Note: prerequisites are already done for us

SSO application in azure (https://portal.azure.com/)
This can be created with the following link:
[Create Application in Entra ID - NN EC Portal](https://nn.service-now.com/nn_ec?id=sc_cat_item&sys_id=f4a6827687d7de5834e864a80cbb35dc&table=sc_cat_item&searchTerm=entra%20id)
In azure go to "Enterprise applications"

image.png

Currently we have 3 enterprise applications.

image.png

For this documentation we will be focusing on A-Blueriq-AZ-Sonarqube.
Open the enterprise application and go to "Single sign-on"

image.png

In the Basic SAML Configuration we have to set an Identifier. This can be whatever you want but give it a meaningful name.
The reply URL will be your sonarqqube main url +"/oauth2/callback/saml

The other fields are not required.

For the attributes & claims we need the following attributes
displayname
email
groups
mkey

Unique user identifier

The screenshot below shows the correct settings.

image.png

Note that if you need to change something, the groups claim is added with the "add a group claim" and not "Add new claim"

image.png

Under SAML certificates download the Federation Metadata XML as we will need it later.

Now back on the right panel select "Users and groups"

image.png
Click the "Add user/group" and select the activate directory group for your application.
For us this is GRBPAA-SR00001. Whether this is a good group or not is up for debate since it contains around 11k users and it's very doubtful whether these are all blueriq users....

On the right panel again select "Owners"

image.png
Click "add" and add the people that you want as owner of the sso application. These are the only people that can modify settings in this sso application

You're now done with the prerequisites

Settings in sonarqube[¶](https://zelda.nn-group.com/docs/nn/blueriq/technical-engineering/sonarqube-configuration/#settings-in-sonarqube)

In order to enable/configure SSO in Sonarqube you will have to log in with the admin account as this gives you access to the Administration tab. (credentials are in keeper

In the Administration tab go to Authentication -> SAML

image.png

Important settings here:

Application ID
Provider ID
SAML login url
Identity provider certificate

The value for these settings can be found in your azure sso application

image.png

"Application ID" = "Identifier (Entity ID)"
"Provider ID" = "Microsoft Entra Identifier"
"SAML login url" = "Login URL"

For the Identity provider certificate we have to open the xml certificate we downloaded in the prerequisites.
Open it and search for the tag "[ds:X509Certificate](https://zelda.nn-group.com/docs/nn/blueriq/technical-engineering/ds-x509certificate)". Take the value of this tag and add it to the Identity provider certificate field in sonarqube. You can now save the configuration.

Now on the right side again select "General" and scroll down until you find "Server base URL"

image.png
Make sure that this URL points to your actual server URL. If you've restored a backup from another server then this may not be correct anymore.

If all is set you should now be able to log in through SAML