# Authentication Setup Guide

Tako v1.25 and above supports two types of token mechanisms for secure authentication with Okta.

## Table of Contents

- [Overview](#overview)
- [OAuth 2.0 Setup (Recommended)](#oauth-20-setup-recommended)
  - [Creating OAuth 2.0 Application](#creating-oauth-20-application)
  - [Private Key Configuration](#private-key-configuration)
  - [API Scopes Configuration](#api-scopes-configuration)
  - [Admin Roles Assignment](#admin-roles-assignment)
  - [Rate Limits Configuration](#rate-limits-configuration)
- [API Token Setup](#api-token-setup)
  - [Creating API Tokens](#creating-api-tokens)
  - [Security Recommendations](#security-recommendations)
  - [Custom Roles Configuration](#custom-roles-configuration)
  - [API Token Rate Limits](#api-token-rate-limits)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Overview

**Authentication Methods:**
1. 🔐 **OAuth 2.0 Tokens** - Modern OAuth 2.0 flow with enhanced security *(Recommended)*
2. 🔑 **API Tokens** - Simple token-based authentication

> **💡 Recommendation**: Use OAuth 2.0 for production environments as it provides better security, audit trails, and granular permissions.

---

## OAuth 2.0 Setup (Recommended)

OAuth 2.0 provides enhanced security with private key authentication and granular scope-based permissions.

### Creating OAuth 2.0 Application

#### Step 1: Create API Services Application
1. Navigate to **Admin Console → Applications → Create App Integration**
2. Select **API Services**

<img width="800" height="450" alt="Create OAuth2 API Services Application" src="https://github.com/user-attachments/assets/c5895e0c-9a10-43bd-b091-6542100fabca" />

#### Step 2: Configure Application Name
1. Give it a descriptive name like **"Tako API OAuth2"**
2. Click **Save** to create the application

### Private Key Configuration

#### Step 3: Configure Client Credentials
1. On the **General Tab**, click **EDIT** button in the **Client Credentials** section
2. Select **Public key / Private Key**
3. Select **Save keys in Okta**
4. Click on **Add Key** button

<img width="800" height="450" alt="OAuth2 Client Credentials Configuration" src="https://github.com/user-attachments/assets/4012bf64-9db7-44d8-996e-6223e40a7509" />

#### Step 4: Generate Private Key
1. Click on **Generate new key**
2. In the bottom section, select **PEM** format
3. Copy the generated private key to clipboard

> ⚠️ **Important**: This private key value goes into the `OKTA_OAUTH2_PRIVATE_KEY_PEM` variable in your `.env` file

<img width="800" height="450" alt="Generate OAuth2 Private Key" src="https://github.com/user-attachments/assets/ccf38df9-8d2e-47dd-89c6-09272105f764" />

### API Scopes Configuration

#### Step 5: Grant API Scopes
1. Click on the **Okta API Scopes** tab
2. Click **Grant** on all scopes ending with **".read"**
3. For enhanced security, grant only specific scopes you need

> 📋 **Best Practice**: By default, select all scopes that end with **".read"** for comprehensive read-only access

<img width="800" height="450" alt="OAuth2 API Scopes Configuration" src="https://github.com/user-attachments/assets/e96b034e-23d2-49d7-9ce0-b437c93ec49b" />

### Admin Roles Assignment

#### Step 6: Assign Administrative Role
1. Click on **Admin Roles** tab
2. Assign the **Read-only Administrator** role to start
3. Add additional custom roles as needed

<img width="800" height="450" alt="OAuth2 Admin Roles Assignment" src="https://github.com/user-attachments/assets/39e09ebd-9ae7-47c2-ab7c-7001d33b6df7" />

### Rate Limits Configuration

#### Step 7: Configure Application Rate Limits
1. Click on **Application Rate Limits** tab
2. Set appropriate rate limits based on your usage requirements

<img width="800" height="450" alt="OAuth2 Application Rate Limits" src="https://github.com/user-attachments/assets/aa05d368-1750-4351-93a8-59790b9363d0" />

> ⚠️ **Critical**: Rate limits determine the `OKTA_CONCURRENT_VALUE` in your configuration. Refer to the [optimal API settings guide](https://github.com/fctr-id/okta-ai-agent?tab=readme-ov-file#-optimal-api-settings-for-maximum-sync-speed-) for concurrent limit values.

<img width="800" height="450" alt="Rate Limits Configuration Table" src="https://github.com/user-attachments/assets/f1c9c0f6-c4ad-413b-a16d-d092016493d6" />

---

## API Token Setup

### Creating API Tokens

#### Step 1: Access Okta Admin Console
1. Login to the Okta admin console with a **read-only administrator account**
2. Navigate to **Security → API → Tokens**
3. Click **Create Token**

<img width="800" height="450" alt="Create API Token Interface" src="https://github.com/user-attachments/assets/724a1688-4202-4f70-9c39-1bf490bdc14f" />

#### Step 2: Configure Token Security
1. Give the token a descriptive name
2. **⚠️ HIGHLY RECOMMENDED**: Restrict the token to a specific IP address or network zone for enhanced security

<img width="800" height="450" alt="API Token Security Configuration" src="https://github.com/user-attachments/assets/466bd36a-fd14-4380-b04b-d0f6522df449" />

### Security Recommendations

- ✅ Always use **IP restrictions** when possible
- ✅ Use **network zones** to limit token access
- ✅ Follow the **principle of least privilege**
- ✅ Regularly rotate API tokens
- ❌ Never embed tokens in client-side code

---

## Custom Roles Configuration

For scenarios requiring additional permissions beyond the read-only administrator role (e.g., listing Okta administrators), you can create custom roles.

### Step 1: Create Custom Role
1. Navigate to **Admin Console → Security → Administrators → Roles**
2. Click **Create New Role**

<img width="800" height="450" alt="Create Custom Role Interface" src="https://github.com/user-attachments/assets/378be975-4787-4c0a-84fd-a5c2d6015df1" />

### Step 2: Configure Role Permissions
1. Select the necessary permissions based on your requirements
2. Click **Save Role** to finalize the configuration

<img width="800" height="450" alt="Role Permissions Configuration" src="https://github.com/user-attachments/assets/28d632cb-3d2e-4aee-8d96-e5245c717a78" />

### Step 3: Create Resource Set
1. Create a resource set for **Identity and Access Management** resources
2. Define the scope of resources this role can access

<img width="800" height="450" alt="Resource Set Configuration" src="https://github.com/user-attachments/assets/e8fa67d7-f63d-4d61-9a51-b840d73237a0" />

### Step 4: Assign Role and Resource Set
Finally, assign both the custom role and resource set to the user or service account that will be used to create the API token.

<img width="800" height="450" alt="Role and Resource Set Assignment" src="https://github.com/user-attachments/assets/f118ead3-17dc-4f26-bf55-c6eb7c7a7cf2" />


API Token rate Limits:

Set the appropriate rate limits. This is IMPORTANT because this decides the OKTA_CONCURRENT_VALUE limit in the configuration
Refer to this table to see how the AP rate limit affects the CONCURRENT_LIMIT value:
https://github.com/fctr-id/okta-ai-agent?tab=readme-ov-file#-optimal-api-settings-for-maximum-sync-speed-

<img width="1078" height="632" alt="image" src="https://github.com/user-attachments/assets/f1c9c0f6-c4ad-413b-a16d-d092016493d6" />

---

## OAuth 2.0 Setup

> 📝 **Note**: OAuth 2.0 setup documentation is coming soon. This method provides enhanced security features including:
> - Token refresh capabilities
> - Granular scope-based permissions
> - Better audit trail
> - Industry-standard security practices

---

## Best Practices

### Security Guidelines
- 🔐 **Use OAuth 2.0** when possible for enhanced security
- 🛡️ **Implement IP restrictions** for all API tokens
- 🔄 **Rotate tokens regularly** (recommended: every 90 days)
- 📊 **Monitor token usage** through audit logs
- 🚫 **Revoke unused tokens** immediately

### Administrative Considerations
- 👥 Use **service accounts** for automated processes
- 📋 Maintain an **inventory** of all active tokens
- 🔍 Regular **access reviews** for custom roles
- 📝 **Document** all custom role configurations

### Troubleshooting
- ❓ **Token not working?** Check IP restrictions and network zones
- ❓ **Permission denied?** Verify custom role assignments
- ❓ **Audit failures?** Confirm resource set configurations

---

## Related Documentation

- [Okta API Documentation](https://developer.okta.com/docs/reference/)
- [OAuth 2.0 Best Practices](https://tools.ietf.org/html/draft-ietf-oauth-security-topics)
- [Okta Security Best Practices](https://help.okta.com/en/prod/Content/Topics/Security/Security.htm)

---

*Last updated: August 31, 2025*
