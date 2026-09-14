Fiuu Payment Wordpress WooCommerce Plugin
=====================

Fiuu Plugin for Wordpress WooCommerce Shopping Cart developed by Fiuu technical team.

Notes
-----

Fiuu is not responsible for any problems that might arise from the use of this module. 
Use at your own risk. Please backup any critical data before proceeding. For any query or 
assistance, please email support@fiuu.com 

![image](https://github.com/user-attachments/assets/ce3f84f5-a48b-4e83-b414-963dfefad4e9)

Downloads
---------
* [WooCommerce Fiuu Plugin](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_WooCommerce)

*Note: both Normal and Seamless plugins are available in this repository — use the `woocommerce_rms_normal/` or `woocommerce_rms_seamless/` folder depending on which integration you need.*


Installations
-------------

![Code > Download ZIP](download-zip.png)

1. Download this plugin from the repository above (`Code` > `Download ZIP`, or `git clone`) and extract the files. The folder you need is `woocommerce_rms_normal/` or `woocommerce_rms_seamless/`, depending on which integration you use.

2. Now, login to your Wordpress backend dashboard, Navigate to Plugins menu.

3. Click on the Add New plugins. Then, upload the downloaded plugin.

4. Once the plugin finish installing, Actived it.

5. Now, navigate to WooCommerce > Settings > Payment Gateways/Checkout.

6. Click on the Payment Gateways | `Fiuu`, fill up the required Fiuu plugin admin configuration setting such as Merchant ID, Verify Key, Secret Key, and Account Type.

   _Optional :_ Enable/Configure the other setting like `Ordering Plugins`, `Payment Title`, `Channel` if required. 

   <sub>`Ordering Plugins`, `Payment Title` only supported in: </sub>

   <sub>1. Normal plugins v2.7.0 and later version. </sub>

   <sub>2. Seamless plugins v2.7.0 and later version.</sub>

7. Save the configuration setting.

8. Log into [Fiuu Merchant Portal](https://portal.fiuu.com), click Transaction > Transaction Settings > End Point Setting.

9. Fill in Callback URL with your shopping cart URL.

   ``Return URL : https://shoppingcarturl/?wc-api=WC_Molpay_Gateway``
  
   ``Notification URL : https://shoppingcarturl/?wc-api=WC_Molpay_Gateway`` 

   ``Callback URL : https://shoppingcarturl/?wc-api=WC_Molpay_Gateway`` 
  
*Replace `shoppingcarturl` with your shoppingcart domain


Contribution
------------

You can contribute to this plugin by sending the pull request to this repository.


Issues
------------

Submit issue to this [repository](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_WooCommerce/issues) or email to our support@fiuu.com


Support
-------

Merchant Technical Support / Customer Care : support@fiuu.com <br>
Sales/Reseller Enquiry : sales@fiuu.com <br>
Marketing Campaign : marketing@fiuu.com <br>
Channel/Partner Enquiry : channel@fiuu.com <br>
Media Contact : media@fiuu.com <br>
R&D and Tech-related Suggestion : technical@fiuu.com <br>
Abuse Reporting : abuse@fiuu.com