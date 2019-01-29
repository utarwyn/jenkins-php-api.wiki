## Initialization

First, you have to construct the **Jenkins** object with at least **1 parameter**.
* The root URL where the Jenkins server is running.
* The username to connect with. *(optional, for a private instance)*
* The API Token associated with the username. *(optional, for a private instance)*

Example:
```PHP
<?php
require "./vendor/autoload.php";

use \Utarwyn\Jenkins\Jenkins;

$jenkins = new Jenkins("URL OF JENKINS", "username", "API_TOKEN");

// You can call many methods directly on this object like:
echo "Version of the server: {$jenkins->getVersion()}<br />";
echo "Number of plugins installed: {$jenkins->getPluginManager()->getNbPlugins()}<br />";
?>
```

### Obtain your Jenkins API Token

1. Go to the root of your Jenkins server and log in.
2. Click on your name in the upper right corner to bring up your user page.
3. Click on ```Configure``` in the left side menu.
4. Click the ```Show API Token...``` button.

You can also change your API token by clicking on the ```Change API Token``` button.