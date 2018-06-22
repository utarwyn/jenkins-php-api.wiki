### Requirements

* PHP 7.1 or higher
* Composer

### Installation

1. Type ```composer init``` in your project directory if you haven't started a project yet.
2. Type ```composer require utarwyn/jenkins-php-api``` to install this package.
3. Require the **vendor/autoload.php** file into your script.

### Initialize the API

Firstly, you have to construct the **Jenkins** object with **3 needed parameters**.
* The root URL where the Jenkins server is started.
* The username to connect with.
* The API Token associated with the username.

Exemple:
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