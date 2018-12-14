This page explains the usage of the Gatekeeper in managing users. 

# Context 
User Management in 5GTANGO is implemented through the [tng-gtk-usr](https://github.com/sonata-nfv/tng-gtk-usr) component.
The Gatekeeper implements some rules, which are explained elsewhere, that complement that component.

# Anonymous user
Anonynous users are users that do not yet posess a token. Anonymous users can have access to the following APIs.

* **User creation:**
* **User login:**
* **Any other endpoint:**

# Authenticated user
Authenticated users posess a token that they use in each request they do to the API, passing the token in the `Authorization` HTTP header, as a `bearer` token.

* **User creation:**
* **User view:**
* **User update:**
* **User deletion:**
* **User logout:**
* **Any other endpoint:**