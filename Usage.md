## Create Client Instance

````php
$client = new Client(
    $username,
    $password
);
````
Replace **$username** and **$password** with the credentials you use to sign in at https://www.versio.nl/login?uri=/customer/. But please be aware for adding the credentials to a (public) Version Control System.

## Important: Whitelist IP Address
 
Please make sure that the IP Address of your server is added to the Versio Customer Portal at: https://www.versio.nl/customer/account/api. 

## Basic setup

The Client instance is providing a way to get the following instances:
 - ``categories()`` Category
 - ``contacts()`` Contact
 - ``dsnTemplates()`` DnsTemplate
 - ``domains()`` Domain
 - ``resellers()`` Reseller
 - ``resellerPlans()`` ResellerPlan
 - ``sslApprovers()`` SSLApprover
 - ``sslCertificates()`` SSLCertificate
 - ``sslProducts()`` SSLProduct
 - ``tld()`` TLD
 - ``webhosting()`` Webhosting
 - ``webhostingPlans()`` WebhostingPlan

So for example you can run a request for listing the categories like this:
````
$client->categories()->list();
````