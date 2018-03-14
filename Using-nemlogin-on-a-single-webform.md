## Enabling nemlogin url
1. On the webform where the nemlogin is to be enabled, go to Edit -> Webform -> Settings:
Or using the URL: node/[nid]/webform/configure.
![](https://github.com/bellcom/drupal_nemid_login/blob/master/images/image001.png)
1. Scroll down to Advanced settings.
1. Select “Include nemlogin link” and save the form.  
![](https://github.com/bellcom/drupal_nemid_login/blob/master/images/image003.png)
1. After opening a webform you will see a nemlogin URL on the top of the form:
![](https://github.com/bellcom/drupal_nemid_login/blob/master/images/image005.png)

## Adding NemID fields
When webform is enabled to use nemlogin URL, those are the list of the fields that will be prefilled automatically:

Logging in with valid CPR:
* CPR
* Name
* Address
* Postal / City

Logging in with valid CVR:
* CVR
* Company name
* Company Address
* Company postal / city
Those fields can be added in the same manner as the regular fields on the form fields page, node/[nid]/webform/components:
![](https://github.com/bellcom/drupal_nemid_login/blob/master/images/image007.png)