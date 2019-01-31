# Initialization

First, you have to construct the **Jenkins** object with at least **1 parameter**.
* Root URL where the Jenkins server is running.
* Username of the account to connect with. *(optional, for a private instance)*
* API token associated with the account. *(optional, for a private instance)*

Usage:
```PHP
<?php
require "./vendor/autoload.php";

use \Utarwyn\Jenkins\Jenkins;

$jenkins = new Jenkins("https://myjenkinsserver.com", "username", "api_token");
?>
```

### Obtain your Jenkins API Token

1. Go to the root of your Jenkins server and log in.
2. Click on your name in the upper right corner to bring up your user page.
3. Click on ```Configure``` in the left side menu.
4. Click the ```Show API Token...``` button.

You can also change your API token by clicking on the ```Change API Token``` button.

# Get server information

All server information are automatically stored in the **Jenkins** object when connecting.