## Installation
Install using Composer
```
$ composer require rocketweb/theme-frontend-prime
```
Theme comes bundled with two modules: UiCore and CheckoutEnhancement. You'll need to install them using Magento CLI:
```
$ bin/magento module:enable RocketWeb_UiCore
$ bin/magento module:enable RocketWeb_CheckoutEnhancement
$ bin/magento setup:upgrade
```
To test if the theme has been installed correctly you can go to **Admin > Content > Design > Themes**. You should see RocketWeb/prime as one of the available themes.

## Setup your custom theme
Create theme folder structure `app/design/frontend/<Vendor>/<theme>`.

Create registration.php
```
<?php
\Magento\Framework\Component\ComponentRegistrar::register(
    \Magento\Framework\Component\ComponentRegistrar::THEME,
    'frontend/<Vendor>/<theme>',
    __DIR__
);
```
Create theme.xml 
```
<theme xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Config/etc/theme.xsd">
    <title>RocketWeb Rogers</title>
    <parent>RocketWeb/prime</parent>
    <media>
        <preview_image>media/preview.png</preview_image>
    </media>
</theme>
```