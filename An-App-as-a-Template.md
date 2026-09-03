## The Goal

The goal is to create a template-based application that can be adapted to the branding of any company or product.

## Template Branding

To successfully compile the template application, it needs a name, color schemes, logos, screenshots, and the APIs to make it functional. By default, the application is compiled with the following values (as an example).

### BrandColor

`#b59a6e`

### favicon

<img src="src/favicon.svg" width="100" alt="logo" title="icon"/>

### businessName

`Business Tracker`

### appName

`BusinessTracker`

### appNameShort

`BusinessTracker`

## Environment Variables

```
VITE_BUSINESS_NAME=Business Tracker
VITE_BUSINESS_APP_NAME=BusinessTracker
VITE_BUSINESS_APP_NAME_SHORT=BusinessTracker
VITE_BUSINESS_COLOR_SCHEME='#b59a6e'
VITE_SUPABASE_DATABASE_URL=
VITE_SUPABASE_ANON_KEY=
```
## Local and Deployment version

During local development and testing, `PWA/OpsmanagerApp/.env` can be used

## App Config

To compile the application, you need to fill different directories with favicons and other data; various scripts are provided for this purpose.

* **`scripts/tauri-icons.sh`**:  populate favicon from svg file https://github.com/pdrosam/BusinessTracker/tree/feature-CI-CD

* **`wizard.sh`**: full console configuration (names, api, favicon, screenshots...) :construction:

## Supabase/Netlify integration

### Netlify

Setup the repo, add and link the supabase plugin, setting this environment variables (Project Configuration > Environment variables > Environment variables)

```
VITE_BUSINESS_NAME=
VITE_BUSINESS_APP_NAME=
VITE_BUSINESS_APP_NAME_SHORT=
VITE_BUSINESS_COLOR_SCHEME=
```
> [!note]
> `VITE_BUSINESS_COLOR_SCHEME` must be `hex: string`
> eg.
> ```
> VITE_BUSINESS_COLOR_SCHEME='#b59a6e'
> ```


and environment variable prefix to `VITE` (Project Configuration > General > Supabase)