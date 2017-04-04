Steps are followed from http://docs.behat.org/en/latest/quick_start.html

## Step1: 
Create a directory where you want to write features and install behat files.

`$ mkdir /Users/gopi/behat3`

## Step2:
get the composer to manage dependencies

`$ curl -sS https://getcomposer.org/installer | php`

Downloading...

Composer (version 1.4.1) successfully installed to: /Users/gopi/behat3/composer.phar
Use it: php composer.phar

Some settings on your machine may cause stability issues with Composer.
If you encounter issues, try to change the following:

The OpenSSL library (0.9.8r) used by PHP does not support TLSv1.2 or TLSv1.1.
If possible you should upgrade OpenSSL to version 1.0.1 or above.

## Step3: 
To create composer.json and update the with behat/behat dependency.

`$ php composer.phar require behat/behat`

Using version ^3.3 for behat/behat
./composer.json has been created
Loading composer repositories with package information
Updating dependencies (including require-dev)
Package operations: 16 installs, 0 updates, 0 removals
  - Installing symfony/yaml (v3.2.6): Downloading (100%)         
  - Installing symfony/polyfill-mbstring (v1.3.0): Loading from cache
  - Installing symfony/translation (v3.2.6): Downloading (100%)         
  - Installing symfony/event-dispatcher (v3.2.6): Downloading (100%)         
  - Installing symfony/dependency-injection (v3.2.6): Downloading (100%)         
  - Installing psr/log (1.0.2): Loading from cache
  - Installing symfony/debug (v3.2.6): Downloading (100%)         
  - Installing symfony/console (v3.2.6): Downloading (100%)         
  - Installing symfony/filesystem (v3.2.6): Downloading (100%)         
  - Installing symfony/config (v3.2.6): Downloading (100%)         
  - Installing symfony/class-loader (v3.2.6): Downloading (100%)         
  - Installing psr/container (1.0.0): Downloading (100%)         
  - Installing container-interop/container-interop (1.2.0): Downloading (100%)         
  - Installing behat/transliterator (v1.1.0): Loading from cache
  - Installing behat/gherkin (v4.4.5): Loading from cache
  - Installing behat/behat (v3.3.0): Downloading (100%)         
symfony/event-dispatcher suggests installing symfony/http-kernel ()
symfony/dependency-injection suggests installing symfony/expression-language (For using expressions in service container configuration)
symfony/dependency-injection suggests installing symfony/proxy-manager-bridge (Generate service proxies to lazy load them)
symfony/console suggests installing symfony/process ()
symfony/class-loader suggests installing symfony/polyfill-apcu (For using ApcClassLoader on HHVM)
behat/behat suggests installing behat/symfony2-extension (for integration with Symfony2 web framework)
behat/behat suggests installing behat/yii-extension (for integration with Yii web framework)
behat/behat suggests installing behat/mink-extension (for integration with Mink testing framework)
Writing lock file
Generating autoload files

## Step4:
$ vendor/bin/behat
                                                                 
  [Behat\Behat\Context\Exception\ContextNotFoundException]       
  `FeatureContext` context class not found and can not be used.  

## Step5: 
To create the FeatureContext file

`$ vendor/bin/behat --init`

+d features - place your *.feature files here
+d features/bootstrap - place your context classes here
+f features/bootstrap/FeatureContext.php - place your definitions, transformations and hooks here

## Step6:
Check the installation

`$ vendor/bin/behat -V`

behat 3.3.0

                                                                