Tako v1.25 and above supports two types of token mechanisms

1. API Tokens
2. Oauth2.0 Tokens

Table of contents
  API token Setup 
  Oauth2.0 Setup 

API Token Setup

1. Login to okta admin console with a read-only administrator account
2. Navigate to Security -> API - Tokens -> Create token

<img width="805" height="447" alt="image" src="https://github.com/user-attachments/assets/724a1688-4202-4f70-9c39-1bf490bdc14f" />

3. Give the token a name and ##**WE HIGHLY RECOMMEND**## you restrict it to an IP or zone

<img width="803" height="437" alt="image" src="https://github.com/user-attachments/assets/466bd36a-fd14-4380-b04b-d0f6522df449" />

Custom Roles

In case you need more permissions (for ex: listing okta admins) in addition to the read-only administrator role, you can create custom roles

Navigate to Admin Console -> Security -> Administrators -> Roles -> create new role

<img width="1103" height="497" alt="image" src="https://github.com/user-attachments/assets/378be975-4787-4c0a-84fd-a5c2d6015df1" />

Then select the necessary permissions and click "Save Role"

<img width="673" height="588" alt="image" src="https://github.com/user-attachments/assets/28d632cb-3d2e-4aee-8d96-e5245c717a78" />

Next, create a resource set and assign Identity and access management resources

<img width="736" height="434" alt="image" src="https://github.com/user-attachments/assets/e8fa67d7-f63d-4d61-9a51-b840d73237a0" />

Finally, assign both the custom role and resource set to the user/service account used to create the API token
<img width="1067" height="457" alt="image" src="https://github.com/user-attachments/assets/f118ead3-17dc-4f26-bf55-c6eb7c7a7cf2" />


