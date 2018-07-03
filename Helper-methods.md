RocketWeb_UiCore module comes with a set of helper methods that can be utilized to facilitate gatting common catalog or user data. 

To use a helper include it in your template file, eg.:
```php
$productHelper = $this->helper('RocketWeb\UiCore\Helper\Product');
```
and call a specific method, eg.:
```php
if ($productHelper->isShowPercentage()): 
    // do something
endif;
```   
Helper methods are split into 4 groups:
- Customer
- Data
- Product
- Store


## Customer 
```php
$helper->isLoggedIn()
```
Checks if the user is logged in

```php
$helper->getCurrentCustomer()
```
Returns the current customer object

```php
$helper->getCurrentCustomerGroup()
```
Returns the current customer group

## Data
```php
$helper->getEnable()
```
Returns true if UiCore module is enabled via admin

```php
$helper->getStyleGuide()
```
Returns true if Style Guide page is enabled

```php
$helper->isShareButtonsEnabled()
```
Returns true if social share buttons option is enabled

```php
$helper->getShareButtonsCode()
```
Returns social share buttons code

## Product
```php
$helper->getCurrentCategory()
```
Gets the current category from the registry or from the first category of a product

```php
$helper->getParentCategory()
```
Gets the parent category of the current category

```php
$helper->getBackUrl()
```
Gets the back url when browsing products/categories, shop url is used as a fallback

```php
$helper->getCurrentProduct()
```
Return the current product if available

```php
$helper->getProduct()
```
Same as above but with error handling

```php
$helper->isProductNew($product)
```
Returns true if product is new, false otherwise

```php
$helper->isProductOnSale($product)
```
Checks if the product is on sale

```php
$helper->getNewLabel()
```
Returns New product label from config

```php
$helper->getSaleLabel()
```
Returns Sale product label from config

```php
$helper->isShowPercentage()
```
Returns true if show percentage option is enabled in config

```php
$helper->getSalePercentage($product)
```
Returns percentage off the original price for a specific product on sale

```php
$helper->getProductLabels($product) 
```
Returns product labels template

## Store
```php
$helper->getCurrentStore()
```
Returnss the current store

```php
$helper->getLocale()
```
Returns the current locale, associated with the current store

