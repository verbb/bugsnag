# Usage

Connect the plugin to your Bugsnag project using `serverApiKey` for PHP reporting and `browserApiKey` for browser reporting in [Configuration](docs:get-started/configuration). They serve different reporting paths; configuring one does not initialise the other.

To test PHP reporting, run this command from your Craft project root. It sends a single exception to Bugsnag:

```shell
php craft exec '\verbb\bugsnag\Bugsnag::$plugin->getService()->handleException(new \Exception("Documentation connection test"))'
```

Find that message in the intended Bugsnag project and check its release stage. If it is missing, check the key, and check that the `releaseStage` setting is one of the values in `notifyReleaseStages`, before adding further instrumentation.

## Early PHP Reporting
We recommend adding the following to your `config/app.php` file. This will capture early initialization errors.

```php
<?php

return [
    'modules' => [
        // ...
    ],
    'bootstrap' => [
        // ...
        '\verbb\bugsnag\Bootstrap',
    ],
];
```


## Using Bugsnag
The Bugsnag plugin will automatically log most exceptions/errors. If you want to log an exceptions/error from a custom plugin, you may use the service methods:

```php
use verbb\bugsnag\Bugsnag;

Bugsnag::$plugin->getService()->handleException($exception);
```

### Adding Breadcrumbs
Breadcrumbs are small events that Bugsnag shows alongside a report to help explain what happened before an error. You can leave a breadcrumb from PHP:

```php
use verbb\bugsnag\Bugsnag;

Bugsnag::$plugin->getService()->breadcrumb('Payment authorized', 'manual', [
    'orderId' => $order->id,
]);
```

Or from Twig:

```twig
{% do craft.bugsnag.breadcrumb('Viewed checkout', 'manual', { orderId: cart.id }) %}
```

## Using Bugsnag on the Frontend
You can log JavaScript errors on your site, by including the following in your Twig templates:

```twig
{% do view.registerAssetBundle('verbb\\bugsnag\\web\\assets\\frontend\\FrontEndAsset') %}
```

This uses the `browserCdnUrl` setting, which defaults to v7.0.0 of the Bugsnag library. You also need to set the `browserApiKey` setting.

If you'd rather include the Bugsnag client in your build and initialize it yourself, there is a helper method to get the browser config based on your plugin settings:

```twig
<script>
    const bugsnagConfig = { ...{{ craft.bugsnag.getBrowserConfig(true) }} }
</script>
```

The method takes one parameter, that toggles if it should return JSON or not.

### Adding Metadata from Templates
If you want to send custom metadata with your request, you may do something like this:

```twig
{% do craft.bugsnag.metadata({ orderId: cart.id }) %}
```

Note that you have to call these methods before you include the JS bundle.

### Adding Browser Breadcrumbs
If you are using the browser JavaScript client, you can also leave browser-side breadcrumbs:

```twig
<script>
    if (window.Bugsnag) {
        Bugsnag.leaveBreadcrumb('Viewed checkout', { orderId: {{ cart.id | json_encode | raw }} }, 'manual');
    }
</script>
```

### Reporting an Exception from Templates
You can report an exception from your templates, when a module or plugin passes one to the template. In this example, `importError` is a PHP exception object. A plain string isn't accepted.

```twig
{% if importError is defined and importError %}
    {% do craft.bugsnag.handleException(importError) %}
{% endif %}
```

## Using the Yii Log Target
The plugin automatically registers a Yii log target that sends Craft/Yii `error` and `warning` log messages to Bugsnag. This includes calls such as `Craft::error()` and `Craft::warning()`.

Logged `Throwable` messages are not reported by the log target by default, because the plugin already reports exceptions through Craft’s error handler. If you want the log target to report logged exceptions too, enable the `logTargetReportExceptions` setting.

## Using Craft Commerce Breadcrumbs
When Craft Commerce is installed, the plugin can automatically leave breadcrumbs for saved orders/carts and saved transactions. Enable the `commerceAutoBreadcrumbs` setting to leave breadcrumbs, and `commerceAutoMetadata` to attach safe order and transaction metadata to reports.

The automatic Commerce metadata is intentionally conservative and avoids payment details, addresses, gateway responses, and other sensitive payloads. It includes identifiers and status-style fields such as order ID, order number/reference, customer/user ID, totals, currency, transaction type/status/code, and gateway ID.

### Advanced Early Registration
For the earliest possible log capture, you can register the log target directly in `config/app.php`. This adds the target to Yii’s log component before Craft plugins and modules are loaded.

```php
<?php

use craft\helpers\App;
use verbb\bugsnag\log\BugsnagTarget;

return [
    'components' => [
        'log' => [
            'targets' => [
                'bugsnag' => function() {
                    return Craft::createObject([
                        'class' => BugsnagTarget::class,
                        'enabled' => App::env('CRAFT_ENVIRONMENT') !== 'dev',
                        'serverApiKey' => App::env('BUGSNAG_SERVER_API_KEY'),
                        'releaseStage' => App::env('CRAFT_ENVIRONMENT') ?: 'production',
                        'notifyReleaseStages' => ['production', 'staging'],
                        'levels' => ['error', 'warning'],
                        'exceptCodes' => [403, 404],
                    ]);
                },
            ],
        ],
    ],
];
```

A target registered here doesn't use the settings in `config/bugsnag.php`, so set each option you need on the target itself. Include every release stage that should send log messages in `notifyReleaseStages`, which only contains `production` by default.
