In order to use nemlogin, the following prerequisites must be fulfilled: 

* Functioning simplesaml installation. 
In which **idp** parameter (**authsources.php**) must be set to a valid IDP provider, e.g. '**https://idp.ballerup.dk/runtime/**’
* SSL certificate

After those prerequisites are met, these modules need to be enabled:
* Drupal nemlogin (drupal_nemlogin)
* Drupal NemID (drupal_nemid)
* CVR Serviceplatformen (cvr_serviceplatformen)
* CVC Serviceplatformen (vcv_serviceplatformen)

## Configuration
Configure Drupal Nemlogin on admin/config/drupal_nemid/nemlogin:
_Full path to simplesaml installation **/var/simplesamlphp**_
_Simplesaml default auth method **balk**_

Configure VCV Serviceplatformen on admin/config/drupal_nemid/vcv_serviceplatformen. Use **test CPR** to test that webservice is working correctly.

Configure CVR Serviceplatformen on admin/config/drupal_nemid/cvr_serviceplatformen. Use** test CVR** to test that webservice is working correctly.
