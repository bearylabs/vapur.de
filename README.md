# Vapur Shopify Theme

Custom Shopify theme based on the **Dawn** reference theme.

This theme serves as the foundation for the Vapur storefront and extends the functionality and design of Shopify’s official Dawn theme.

## Base Theme

This project is built on top of **Shopify Dawn**, Shopify's official reference theme for Online Store 2.0.

Dawn is optimized for performance, accessibility, and flexibility.
This repository customizes and extends Dawn for project-specific requirements.

Original repository:
https://github.com/Shopify/dawn

---

# Requirements

Before working with this theme, install:

* Git
* Nix with flakes enabled

The Nix flake provides the Shopify CLI used by this project. You do not need to install Shopify CLI globally.

Enter the development shell:

```
nix develop
```

Login to Shopify:

```
shopify login
```

---

# Development

Use the Nix development shell as the main workflow.

```
nix develop
```

From inside the shell, run a local development server connected to a Shopify store:

```
shopify theme dev --store ifj66m-g0.myshopify.com
```

Or run it in one command without entering an interactive shell:

```
nix develop -c shopify theme dev --store ifj66m-g0.myshopify.com
```

This will:

* upload the theme to your development store
* start a local development server
* enable hot reload when files change

Run theme checks:

```
nix develop -c shopify theme check
```

---

# Project Structure

```
.
├── assets/        # CSS, JS, images
├── config/        # theme settings
├── layout/        # theme layout files
├── locales/       # translations
├── sections/      # dynamic Shopify sections
├── snippets/      # reusable components
├── templates/     # page templates
```

---

# Deployment

GitHub is the source of truth for this theme. Deploy by pushing commits to the Shopify-connected branch:

```
git push
```

Shopify syncs the connected GitHub branch to the store theme. Do not use `shopify theme push` for normal deployment.

Use direct Shopify CLI sync only for troubleshooting or manual recovery:

```
nix develop -c shopify theme push --store ifj66m-g0.myshopify.com
nix develop -c shopify theme pull --store ifj66m-g0.myshopify.com
```

---

# Version Control

Git is the source of truth for theme code. Make theme code changes in this repository, commit them, and push them to GitHub.

The Shopify store is connected to the GitHub branch and is updated from GitHub. Avoid editing theme code directly in Shopify admin unless the change is intended to be synced back to GitHub.

Store content and Shopify admin data live inside Shopify and are **not version controlled**.

Recommended workflow:

1. Enter the Nix shell with `nix develop`
2. Develop and preview using `shopify theme dev --store ifj66m-g0.myshopify.com`
3. Test using `shopify theme check`
4. Commit changes
5. Push to GitHub with `git push`

---

# Customization

All custom modifications should be clearly separated from upstream Dawn logic whenever possible to make updates easier.

Typical customizations include:

* UI and branding changes
* additional sections
* custom Liquid logic
* JavaScript enhancements

---

# License

This theme is based on **Shopify Dawn**, which is released under the MIT license.

Any additional code in this repository follows the same license unless stated otherwise.
