[setup-guide]: http://www.nightscout.info/wiki/welcome
[azure-portal]: https://manage.windowsazure.com
[repo]: https://github.com/bewest/share2nightscout-bridge
[releases]: https://github.com/bewest/share2nightscout-bridge/releases
[Azure Pass]: http://azure.nightscoutfoundation.org/

Setting up the Share to Nightscout bridge on Azure is very easy assuming you already have a Nightscout website hosted on Azure.  If you do not have a Nightscout website, it may be easier to [[Deploy to Heroku]].  Or, visit the [Nightscout Setup Guide][setup-guide] to setup a new Nightscout website on Azure.  

**If you plan to use the bridge on Azure, you are advised to obtain an [Azure Pass][Azure Pass] from the Nightscout Foundation.  The Pass will eliminate the cost associated with the recommended "Basic" hosting plan for several months.**

### Deployment Overview

You will perform the following steps to deploy the Share to Nightscout bridge.

* Download the latest bridge sidecar
* Change the Nightscout website configuration
* Deploy the bridge sidecar as a webjob
* Verify operation

#### Download the bridge sidecar

1. Visit the [share2nightscout-bridge releases][releases] page.

2. Download the **nightscout-sidecar.zip** file from the latest release to your computer.

#### Add Nightscout website variables

1. Login to the [Azure Management Portal.][azure-portal]  

2. Click on your website name, then click on the Configure tab.
![Configure tab](https://camo.githubusercontent.com/bddd0189e2953c20fc5368cf831f4aa0b3f4afed/687474703a2f2f692e696d6775722e636f6d2f64495052486a742e706e67)

3. Scroll down to option for "ALWAYS ON".  Change the setting from off to on.  If it is greyed out, you must first change your website hosting plan to "Basic" on the Scale tab for your website.  Without the Always On option, your bridge will not operate continuously, and your Nightscout website will not update reliably.  **If you do not have an active Azure Pass obtained from the Nightscout Foundation, Basic web hosting services will cost about $50 per month.**

4. Scroll down to the "connection strings" section and add the `DEXCOM_ACCOUNT_NAME` and `DEXCOM_PASSWORD` variables.  Add the `API_SECRET` variable if it is not already present.  `API_SECRET` must be at least 12 characters long.  Press Save at the bottom of the page to save your changes. **All variables must have their type set to Custom.  The default is SQL Database, which will not work.**
![Connection strings](https://camo.githubusercontent.com/5edf8f4a1f3278051d1ef367fca9c2ec82d6bb13/687474703a2f2f692e696d6775722e636f6d2f6d3368424e6c452e706e67)

#### Deploy the bridge sidecar

1. Click on the Webjobs tab for your website
![Webjobs](https://camo.githubusercontent.com/f920045873ed8bf186e49c23e8719edbce158ea4/687474703a2f2f692e696d6775722e636f6d2f524b6d7a38444f2e706e67)

2. Click **Add a job** to create a new webjob.
![Add a job](https://cloud.githubusercontent.com/assets/7684327/6658357/265f28f4-cb3d-11e4-880b-3e2659274fe5.png)

3. Enter a name such as `share-ns-bridge` in the **Name** field.

4. Click **Browse for file** and choose the **nightscout-sidecar.zip** file you downloaded.

5. Click the check mark in the bottom right to add the webjob.
![webjob config](https://camo.githubusercontent.com/fd348907969903b2b5b09b69faaf5a4ffb7461f8/687474703a2f2f692e696d6775722e636f6d2f334c314837396f2e706e67)

6. After adding the new webjob, your job will transition to the `Running` state after a few moments.
![Running job](https://cloud.githubusercontent.com/assets/7684327/6658350/f0867430-cb3c-11e4-9917-3a71c7bbd423.jpg)

#### Verify operation

Nightscout requires at least three value BG readings to display data.  If you are deploying a brand new website with your bridge, expect to wait 15 minutes before you see data.  If you're re-using an existing website that has recent BG data, you may only need to wait a few minutes.  Once you verify that your website is showing current data, you are done.

#### More information

See the [README][repo] for details about additional variables you can set to control how your bridge operates.