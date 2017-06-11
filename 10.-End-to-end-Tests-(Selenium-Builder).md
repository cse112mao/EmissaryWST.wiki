**Note:** End to end testing will be done using SauceLabs and Selenium Builder. Please install [Selenium Builder for Firefox](http://seleniumbuilder.github.io/se-builder/) and sign up to [SauceLabs](https://saucelabs.com/) before proceeding. Despite SauceLabs being a paid service, we were able to get a 3 month trial when we emailed SauceLabs support telling them about CSE 112 and the reason why we needed its services. So email them!

**Set-Up**
1. While on the page you want to test, right click and select "Launch Selenium Builder" (should be under "Inspect Element"). The builder should launch.
2. Click >>Manage plugins and install the Sauce for Selenium Builder. Return to the original view.

**Create new Selenium Builder tests**
1. Click the "Record" button to start recording. 
2. Select "File>Sauce Settings" from the menu bar at the top and enter in your Sauce Lab username and the Access Key. Find your Access Key on your "My Profile" page in Sauce Labs.
3. Click around to generate your test. When you are done, click "Stop recording".
4. To run the test, select "Run>Run on Sauce OnDemand". This will bring up the Sauce Settings. Input the Sauce Lab username and the Access Key if it has not saved from step 4. Then click OK.
5. Upon clicking "OK", a new tab in Firefox should open with SauceLabs emulating the tests. 
6. "File>Export" the script to save it as a .json file. Move this file into the client\test\selenium folder.

**Run and Verify Existing Selenium Builder Tests**
1. Click the ">>Open a script or suite" tab to open an existing script.
2. The scripts are located under the client\test\selenium folder. Click on any of the scripts. 
3. To run the test, select "Run>Run on Sauce OnDemand". This will bring up the Sauce Settings. Input the Sauce Lab username and the Access Key if it has not saved from step 4. Then click OK.
4. Upon clicking "OK", a new tab in Firefox should open with SauceLabs emulating the tests. 

**Integrating Selenium Builder to TravisCI so it runs post-deployment**
1. Go to .travis.yml file and look under "after_deploy:". There should be a number of commands that start with "se-interpreter". These are the commands that run the Selenium Builder scripts in the different environments. 
2. If you want to add additional files for testing or add additional browsers/versions to test, navigate to test/selenium_builder_config_files and open up any of the json files present. 
3. In order to add additional scripts for testing, add the directory where the script file resides under the "script" section. 
4. In order to add additional browser options, change the "browserOptions" specifications. The current state of the config files are a workaround to a problem where adding more than one "browserOptions" to a single config file will result in an error. 


