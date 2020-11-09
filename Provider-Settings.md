# Provider Settings

On this page alle necessary provider settings are explained in detail:

## All Plugin settings:

![Settings Overview](https://user-images.githubusercontent.com/7657717/98542170-cd4de000-2290-11eb-8d09-a3acfc39c5be.jpg)

This image shows all available plugin settings, but on this page only the provider settings are explained. For the advanced settings please have a look at the 'Advanced Settings' page.


## Custom Provider:
It is possible to configure a custom provider within the OpenID plugin. This can be used e.g. for a self-hosted Keycloak or another OpenID Connect server.

![Costum Provider Settings](https://user-images.githubusercontent.com/7657717/98542174-ce7f0d00-2290-11eb-89dc-ea6243dacd27.jpg)

- In general every certified OpenID Provider should have the endpoint `.../.well-known/openid-configuration`. It is important that this endpoint is used in the text field 'configuration URL', because this URL is used to get all important endpoints for authentication, token validation and user details.
- It is also important the enter a valid client_id and client_secret. If you don't have these information, ask the person responsible for your OpenID Connect provider. 


## OpenID Connect Provider Settings:

Besides the custom provider this plugin currently supports ORCID, Google, Microsoft and Apple as OpenID Connect Provider. To get them to work only the client_id and secret is required, because the plugin already knows the `.../.well-known/openid-configuration` for each provider.

How to get the client_id and the client_secret is explained in the below.

![OpenID Connect Settings](https://user-images.githubusercontent.com/7657717/98542178-cf17a380-2290-11eb-9f7e-c636324de9af.jpg)


### ORCID:

Go to https://orcid.org/developer-tools and sign in:

![orcid dev tools](https://user-images.githubusercontent.com/7657717/98542186-d048d080-2290-11eb-8d8c-89c88a19be80.jpg)

Click "Register for the free ORCID public API"

Enter necessary information for your Application:

**It is important that you use the redirect URL which is shown in the OpenID Plugins Settings for ORCID, otherwise the authentication process will thrown an unknown redirect error.**

![ORCID application](https://user-images.githubusercontent.com/7657717/98542187-d0e16700-2290-11eb-8bf0-0b33b4f6bc88.jpg)


### Google:
Go to https://console.developers.google.com/apis/credentials : (If you do not have a project yet, you have to create a new one.)

Create new Login Credentials (**OAuth client ID**):

![google oauth](https://user-images.githubusercontent.com/7657717/98542183-cfb03a00-2290-11eb-96fe-c30ac3fdfa36.jpg)

Enter necessary information for your Application:

**It is important that you use the redirect URL which is shown in the OpenID Plugins Settings for Google, otherwise the authentication process will thrown an unknown redirect error.**

![google oauth data](https://user-images.githubusercontent.com/7657717/98542184-d048d080-2290-11eb-9fe7-b65607a27c79.jpg)

A tutorial can be found here: https://developers.google.com/identity/protocols/oauth2/openid-connect


### Microsoft:

Go to the Azure portal: https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/Overview (You need to register for Azure if you have not already done so.)

Go to "App registrations" (left menu) and click "new registration". Enter all necessary information and klick register.

![App registration](https://user-images.githubusercontent.com/7657717/98550028-d8f2d400-229b-11eb-9d00-05c037fe22c0.jpg)

When finished, go to "Certificates & secrets" and create a new secret and copy&paste it to the OpenID plugin settings.
The Application (client) ID can be found under Overview.

![new secret](https://user-images.githubusercontent.com/7657717/98550388-574f7600-229c-11eb-90b5-15b88be93faf.jpg)




