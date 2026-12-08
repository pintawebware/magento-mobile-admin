# Security fix (2.0.3, December 2026)

Version 2.0.3 fixes security issues in the mobile API: unauthenticated actions (device-token update/delete, a test action
that sent push notifications), SQL injection in the order and client filters, and a weak token check. **Update every
installation** with `var/connect/Magento_Mobile_Admin_API-2.0.3.tgz` (Magento Connect "Direct package file upload", as below).
Tokens of active administrators keep working.

 Для установки модуля необходимо:
 
 1. Disable Compilation (System->Tools->Compilation->Disable)
 ![step 1](./Resource/img/1.png)
 2. Disable Cache (System->Cache Management->Select All->Disable)
 ![step 2](./Resource/img/2.png)
 3. Open page for install module (System->Magento Connect->Magento Connect Manager)
     -in block "Direct package file upload" select file and click Upload.
![step 4](./Resource/img/3.png)
 4. If there are no installation errors, you can use the module for the application.

 Installation is done.

#### Use this link to download applications:
 * [Google Play](https://play.google.com/store/apps/details?id=com.pinta.magento.magentomobileadmin)
 * [AppStore](https://itunes.apple.com/ua/app/magento-mobile-admin/id1229150311?l=ru&mt=8)

 For log in app, please, use **admin email** and password.