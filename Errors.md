#Errors:
* When we enable code coverage we get error with phantom.js (2.1.1) - **"Unable to set Cookie"**. Using selenium has no issues. 
This [ISSUE](https://github.com/ariya/phantomjs/issues/14047) is still not resolved for all versions.
It has only cherry-pick [FIX](https://github.com/nkovacs/selenium-standalone-phantomjs/tree/62f2a2a56ddbce1c13218aabe60f516afdeffdd8) for linux.