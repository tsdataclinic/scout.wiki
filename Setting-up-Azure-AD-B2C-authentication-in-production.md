If you followed the instructions for local development in the repo's readme you must have noticed that we never had to configure authentication. This is because the Scout app uses a fake auth flow that relies on a JWT in local development. This is fine when working locally but obviously not secure at all if you wanted to deploy to production.

For a production deployment, Scout expects Azure AD B2C authentication.

Add the following to your `.zshrc` or `.bash_profile` (depending on which shell you are running). If you are on Windows, you will need to add these as environment variables on your PowerShell, or whichever shell you use.

```bash
export SCOUT_AZURE_CLIENT_ID='===REPLACE_ME==='
export SCOUT_GITHUB_CLIENT_ID='===REPLACE_ME==='
export SCOUT_GITHUB_CLIENT_SECRET='===REPLACE_ME==='

# should be of the form 'my_azure_team_name.b2clogin.com'
export REACT_APP_SCOUT_AZURE_AUTHORITIES='===REPLACE_ME==='

# should be of the form 'https://my_azure_team_name.b2clogin.com/my_azure_team_name.onmicrosoft.com/B2C_1_auth_policy_name'
export REACT_APP_SCOUT_AZURE_FULL_AUTHORITY_URL='===REPLACE_ME==='

# should be of the form 'https://my_azure_team_name.onmicrosoft.com/my-api/MyApi.API'
export REACT_APP_SCOUT_AZURE_B2C_SCOPES='===REPLACE_ME==='

# should be of the form 'B2C_1_auth_policy_name'
export SCOUT_SERVER_AZURE_B2C_AUTH_POLICY_NAME='===REPLACE_ME==='

# should be of the form 'https://my_azure_team_name.b2clogin.com/my_azure_team_name.onmicrosoft.com/v2.0/.well-known/openid-configuration'
export SCOUT_SERVER_AZURE_B2C_IDENTITY_METADATA_URI='===REPLACE_ME==='

export REACT_APP_SCOUT_GITHUB_CLIENT_ID=$SCOUT_GITHUB_CLIENT_ID
export REACT_APP_SCOUT_AZURE_APP_CLIENT_ID=$SCOUT_AZURE_CLIENT_ID
export SCOUT_SERVER_GITHUB_CLIENT_ID=$SCOUT_GITHUB_CLIENT_ID
export SCOUT_SERVER_GITHUB_CLIENT_SECRET=SCOUT_GITHUB_CLIENT_SECRET
export SCOUT_SERVER_AZURE_APP_CLIENT_ID=$SCOUT_AZURE_CLIENT_ID
```

You'll probably notice that there are now a lot more environment variables than what you needed for local development!

Replace all variables that say `===REPLACE_ME===` with their appropriate values. You will need to set up a few things first to get these values.

### GitHub configuration

If you followed the steps in the readme for local development you should already have the necessary GitHub Client ID and Client Secret configured, so there's nothing else you need to do.

### Azure AD B2C configuration

Scout uses Azure AD B2C for authentication. You will need to set up an Azure AD B2C tenant to generate the API keys you need to support Scout authentication. This is more complicated to set up.

1. [Register an Azure AD B2C tenant](https://docs.microsoft.com/en-us/azure/active-directory-b2c/tutorial-create-tenant).
2. [Register a web application](https://docs.microsoft.com/en-us/azure/active-directory-b2c/tutorial-create-tenant) in your Azure AD B2C tenant.
3. [Add a web API](https://docs.microsoft.com/en-us/azure/active-directory-b2c/add-web-api-application) so Azure can accept and respond to requests of client applications that present an access token.
4. [Add any identity providers you want](https://docs.microsoft.com/en-us/azure/active-directory-b2c/add-identity-provider) if you want to allow social media logins, such as through Facebook or Google.
5. [Set up a sign-up and sign-in policy for Azure AD B2C](https://docs.microsoft.com/en-us/azure/active-directory-b2c/add-sign-up-and-sign-in-policy) so that the necessary authentication flows can be enabled.

Once these are all set up you can update the necessary Azure environment variables with the appropriate values.
