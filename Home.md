## Welcome to the Beanstream PHP SDK wiki!
(NOTE: This wiki is still under development)

Here you will find out all the information you need to get started accepting credit card and Interac payments on your website.

The PHP Beanstream SDK makes payments simple and painless. You can get up and running in 3 steps:

Want to jump ahead? Check out our [API](https://github.com/Beanstream-DRWP/beanstream-dotnet/wiki/APIs) documentation.

## Step 1: Create a Test Account
Head over to the [Beanstream](http://developer.beanstream.com/) site and click the Quick Start button to [create your account](http://developer.beanstream.com/create-test-account/). Take note of the Merchant ID it gives you.

## Step 2: Download the SDK
Check out the source [here](https://github.com/Beanstream-DRWP/beanstream-dotnet) and build the dll. Or download the official release version from the Beanstream site.

Add the dll to your project.

## Step 3: Run this example code
Create a test class in your project and add the following code:

```php
<?php
$bm = new \Beanstream\Messanger(YOUR_MERCHANT_ID, YOUR_API_PASSCODE);

try {
    $ts = $bm->payment(array(
        'order_number' => '100001234',
        'amount' => 100.00,
        'payment_method' => 'card',
        'card' => array(
            'name' => 'John Doe',
            'number' => '5100000010001004',
            'expiry_month' => '02',
            'expiry_year' => '17',
            'cvd' => '123'
        )
    ));
} catch (\Beanstream\Exception $e) {

}
```

Switch the merchant ID value from YOUR_MERCHANT_ID to your actual merchant ID.

Next, head to the [Merchant Member Area](https://www.beanstream.com/admin/sDefault.asp) and navigate to
 
**Administration** -> **Account** -> **Order Settings**

Copy the API Key and replace the ApiKey variable's "YOUR_API_PASSCODE" with your actual API key.

Run the code to make a payment!

