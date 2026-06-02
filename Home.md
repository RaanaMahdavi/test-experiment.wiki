Request a new enterprise application in [Azure Active Directory (AAD)](https://nn.service-now.com/nn_ec?id=sc_cat_item&sys_id=f4a6827687d7de5834e864a80cbb35dc). The name of the application should follow the pattern: payments-nova-VENDOR-sso

Setting up the SSO integration[¶](https://zelda.nn-group.com/docs/payments/payment-insights/ops/sso/#setting-up-the-sso-integration)

Access the [Azure Portal](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps) and select your newly created application.

Certificates & Secrets[¶](https://zelda.nn-group.com/docs/payments/payment-insights/ops/sso/#certificates-secrets)

In order to start the SSO configuration, you need to create a new client secret. To do this, follow the steps below:

Click on Certificates & Secrets
Click on New client secret
Add a description and select the expiration date (Usually 1 year)
Copy the Value and the Secret ID and save it in Keeper
Authentication[¶](https://zelda.nn-group.com/docs/payments/payment-insights/ops/sso/#authentication)

Click on Authentication
Click on Enterprise applications
Select SAML
Click on Upload metadata file and select the XML provided by the vendor
It should autofill all the required fields in the SAML configuration
Manual configuration[¶](https://zelda.nn-group.com/docs/payments/payment-insights/ops/sso/#manual-configuration)

Sometimes the metadata file provided by the vendor is not enough to fill all the required fields. In this case, you need to fill the fields manually. To do this, follow the steps below: