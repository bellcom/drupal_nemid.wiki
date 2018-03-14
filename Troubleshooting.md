Here is the list of known problems and the most obvious solutions to them.
### Nemlogin link is not present on the form
* Make sure it is enabled on the webform settings form: node/[nid]/webform/configure
* Make sure the simplesaml is fully functioning: admin/config/drupal_nemid/nemlogin 
* Make sure simplesaml integration is set up: and your don’t get any error on page load: admin/reports/status
### Login is successful but fields are not filled in automatically
* Make sure you have the right set of fields enabled (NemId fields for person/company): node/[nid]/webform/components
* Make sure you are logging in with the right NemID (personal for person fields, company for company fields)
* Make sure you CRP Service is set up properly: admin/config/drupal_nemid/vcv_serviceplatformen
* Make sure you CVR Service is set up properly: admin/config/drupal_nemid/cvr_serviceplatformen
