# Integration

The integration provides a straightforward way for an external system to connect to Valueguard's Valuation service.

## Integration Flow

The Valuation service currently uses OAuth for authentication and is built around a **project**, which represents the configuration and context for a valuation session.

The integrating company is responsible for:

1. Authenticating the Valueguard user.
2. Storing the credentials required to obtain new access tokens.
3. Mapping data from its own system to the Valueguard project structure.
4. Creating or retrieving a project.
5. Redirecting the user to the Valuation service.

Once the valuation has been completed, the generated PDF report can optionally be retrieved by the integrating system. Alternatively, an integration-specific upload button can be added to the application to send the report directly back to the integrating company.

---

## 1. Store the Customer's Credentials

The integration needs a way to authenticate the Valueguard user.

The recommended approach is to store the user's `refresh_token`. Alternatively, username/password credentials may be stored in the client's integration settings if that authentication flow is being used.

### Obtaining the Initial `refresh_token`

To obtain the initial `refresh_token`, the OAuth authorization flow can be used with a callback URL pointing to the integrating company's server.

> **Note:** The redirect URL must be registered and approved by Valueguard beforehand.

### Step 1 — Redirect the User to Valueguard

Update the `redirect_uri` to point to your callback endpoint:

```text
https://auth.valueguard.se/authorize?response_type=code&client_id=GQAvJLv0BLhSuH86RqOItCDr9IDzPcyp&redirect_uri=https://valueguard.se/callback&scope=openid%20profile%20email
```

The user will be prompted to log in to Valueguard.

### Step 2 — Handle the Callback

After successful authentication, Valueguard redirects the user back to the configured callback URL with an authorization `code`.

The authorization code can then be exchanged for:

* an `access_token`
* a `refresh_token`

The `refresh_token` can be stored and used to obtain new `access_token` values without requiring the user to log in again.

> See **Authentication → Code** in the Valueguard API documentation for details.

---

## 2. Create the Project

A project forms the foundation of the valuation experience and can contain the information already known about the property or customer.

There are two ways to handle project creation.

### 2.a Create the Project from Your System

The integrating system can create the project and populate it with the available property and customer information.

The project structure and supported parameters are described in the project documentation.

> **Note:** If an empty project is submitted, the user will start the valuation without any pre-filled information.

Once the project has been created, the user can be redirected directly into the Valuation service using:

```text
https://analytics-prod.valueguard.se/auto-login?access_token={access_token}&project_id={project_id}
```

Where:

* `access_token` is the authenticated user's current access token.
* `project_id` is the ID of the created project.

### 2.b Let Valueguard Create the Project

*Integration-specific solution*

Valueguard can also handle project creation on behalf of the integrating system.

In this case, the integration only needs to provide:

* `integration_type`
* `integration_id`

Valueguard uses these values to create or resolve the corresponding project and return the resulting `project_id`.

This option requires an integration-specific implementation.

---

## 3. Retrieve the Finished PDF Report *(Optional)*

After the valuation has been completed, the resulting PDF report can optionally be transferred back to the integrating system.

There are two supported approaches.

### 3.a Download the PDF from Your System

Using the user's `access_token` together with the `project_id`, the integrating system can retrieve the finished PDF report.

Instructions are available here:

https://github.com/Valueguard-Index-Sweden/valueguard-python-client/wiki/integration-pdf

### 3.b Upload from the Valueguard Application

*Integration-specific solution*

An upload button can also be added directly to the Valuation application.

This allows the user to send the completed report directly to the integrating company's system without requiring the company to poll or retrieve the PDF separately.

This requires an integration-specific implementation between Valueguard and the integrating company.