In You want to update an old Gpeasy-version or a Typpesetter-version less than 5.1 
* make a backup and update to php 7.3 or 7.4 (not php8) !
* rename the existing include-directory to include.old and copy the include directory of this version at is place
* Login and watch whether You have problems with Themes and addons
* Debugging  : Edit the gpconfig.php : 

169 defined('gpdebug') or define('gpdebug',**true**);

177 define('gpdebugjs',**true**); ---> Typesetter CMS outputs uncompressed 
javascripts when gpdebugjs is set to true (if you are logged in).

 evtl. 186 @ini_set('display_errors',**1**); <- also a hook in the CMS

* If You have problems with themes. evtl. re-registration of themes helps. Typesetter 5.1.1 has [newer themes](https://github.com/gtbu/Online-Themes).
* Problems with [old addons](https://github.com/gtbu/Online-Plugins) can sometimes be unsolvable because the file-api had some changes since gpeasy.

_Evtl. You will have to remove some themes and plugins._

** In the wiki of version 5.2 [updating to still higher versions](https://github.com/gtbu/Typesetter5.2/wiki/Updating-from-old-versions) after this is described