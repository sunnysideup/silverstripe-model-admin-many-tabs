# Silverstripe model-admin-many-tabs module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-model-admin-many-tabs.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-model-admin-many-tabs)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-model-admin-many-tabs/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-model-admin-many-tabs/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-model-admin-many-tabs/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-model-admin-many-tabs?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/model-admin-many-tabs/version)](https://packagist.org/packages/sunnysideup/model-admin-many-tabs)
[![License](https://poser.pugx.org/sunnysideup/model-admin-many-tabs/license)](https://packagist.org/packages/sunnysideup/model-admin-many-tabs)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/model-admin-many-tabs/d/monthly)](https://packagist.org/packages/sunnysideup/model-admin-many-tabs)


## TL;DR

```php

// namespace statement here

// use statements here

class MyModelAdmin extends ModelAdmin
{

    public function getEditForm($id = null, $fields = null)
    {
        $form = parent::getEditForm($id, $fields);

        if (MySpecialClass::class === $this->modelClass) {
            TabsBuilder::add_many_tabs(
                $arrayOfTabs = [
                    [
                        'TabName' => 'LowCostSales',
                        'Title' => 'Low Cost Sales',
                        'List' => Order::get()->filter(['Total:LowerThan' => 400]),
                        'AllowAddNew' => true, // modeladmin must have CMSEditLink
                    ],
                    [
                        'TabName' => 'HighCostSales',
                        'Title' => 'High Cost Sales',
                        'List' => Order::get()->filter(['Total:GreaterThan' => 400]),
                    ]
                ],
                $form,
                $this->modelClass,
                $itemsPerPage = 10
            );
        }
        return $form;
    }
}
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/model-admin-many-tabs
```

### Configuration



In the `_config` folder you will find the `model-admin-many-tabs.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `model-admin-many-tabs.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
