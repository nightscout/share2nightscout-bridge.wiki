[repo]: https://github.com/bewest/share2nightscout-bridge
[releases]: https://github.com/bewest/share2nightscout-bridge/releases
[heroku]: https://www.heroku.com
[github]: https://github.com
[c-r-m]: https://github.com/nightscout/cgm-remote-monitor
[heroku-lab]: http://www.nightscout.info/wiki/labs/how-to-heroku
[update-fork]: http://nightscout.github.io/pages/update-fork/

Setting up the Share to Nightscout bridge on Heroku is very easy whether you have an existing Nightscout website or not.  You can setup the bridge to work with a Nightscout website hosted by Azure, Heroku, or anywhere else.  Heroku is a web hosting service like Windows Azure, however they structure usage and billing differently.  

Note: Heroku pricing has changed. The "dynos" used when setting up and running both the site and the bridge now cost $7 a month for 24/7 usage. They are free if they sleep 6 hours a day, but some users have reported issues running the free dynos. 

Options: $7/month **each** for the bridge and site using Heroku. OR, set up a free Azure site and set up the bridge on Heroku, which would be $7. 


### Deployment Overview

You will perform the following steps to deploy the Share to Nightscout bridge on Heroku.

* Setup a Heroku account (if necessary)
* Deploy a Nightscout website (if necessary)
* Deploy a Nightscout bridge 
* Verify operation

#### Setup a Heroku account (if necessary)

Skip this step if you already have a Heroku account.  

1. Browse to [Heroku][heroku] and sign up for an account.  
2. Once logged into Heroku, click on your username in the top left of the Heroku Dashboard, then click "Manage Account."  
3. Click "Billing"  Add a credit card for payment information.  You should not be charged for running a Nightscout website or bridge, but you need payment information on file before you deploy any apps.

#### Deploy a Nightscout website (if necessary)

Skip this step if you already have a Nightscout website setup on Heroku or Azure that you wish to use for the bridge.  

If you need a Nightscout website for the bridge, follow the general steps below.  For detailed instructions, you can look at the [Nightscout Heroku lab][heroku-lab].

1. Login to your [GitHub][github] account.  If you don't have a GitHub account, create one.
2. Fork a copy of [cgm-remote-monitor][c-r-m] to your GitHub account.  
    * If you are doing this for the first time, you may find the [Github Step](http://www.nightscout.info/wiki/welcome/monitor-cgm-web) section helpful from the Nightscout setup guide.
    * If you already have a copy of cgm-remote-monitor, you do not need to fork a copy. Use the [Update My Fork tool][update-fork] to verify you have the most recent sources for the `Master` branch and update as necessary.) 
3. From your copy of cgm-remote-monitor on GitHub, click the purple **Deploy to Heroku** button in the README.
![Deploy to Heroku](http://www.nightscout.info/wp-content/uploads/2015/04/heroku_setup-deployfromgithub.png)

4. On the Heroku deploy screen, enter an app name for your website.
![App Name](http://www.nightscout.info/wp-content/uploads/2015/04/heroku_setup-appname.png)

5. Enter a 12 character password for the `API_SECRET` variable. Note: Your API_SECRET value must be at least 12 characters. (You do not need to fill in any of the other variables.)
![API_SECRET](http://www.nightscout.info/wp-content/uploads/2015/04/heroku_setup-api_secret1.png)

6. Scroll down and click the purple **Deploy for Free** button.
![Deploy for Free](http://www.nightscout.info/wp-content/uploads/2015/04/heroku_setupDeploy-for-Free.png)

7. After your website has deployed, click the **View It** link at the bottom of the page to verify that you see a Nightscout website with no data (e.g., a site with a black screen that shows the time on the left and dashes on the right). 

#### Deploy a Share to Nightscout bridge

1. Login to your [GitHub][github] account.  If you don't have a GitHub account, create one.
2. Fork a copy of [share2nightscout-bridge][repo] to your GitHub account.
3. From your copy of share2nightscout-bridge on GitHub, click on the purple **Deploy to Heroku** button.
![Deploy to Heroku](http://www.nightscout.info/wp-content/uploads/2015/04/bridge_deploy-to-heroku.png)

4. On the Heroku deploy screen, enter an app name for your bridge.
![Name Bridge App](http://www.nightscout.info/wp-content/uploads/2015/04/bridge_appname.png)

5. Enter the `API_SECRET` used for your Nightscout website.
![API_SECRET](http://www.nightscout.info/wp-content/uploads/2015/04/bridge_apisecret2.png)

6. Enter your Dexcom Sharer username as the `DEXCOM_ACCOUNT_NAME` variable.
![Dex Share User](http://www.nightscout.info/wp-content/uploads/2015/04/bridge_dexpuser.png)

7. Enter your Dexcom Sharer password as the `DEXCOM_PASSWORD` variable.
![Dex Password](http://www.nightscout.info/wp-content/uploads/2015/04/bridge_dexpassword.png)

8. Enter your Nightscout website hostname as the `WEBSITE_HOSTNAME` variable.  **Do not include http:// or https://. Do not include / at the end.**
![Web Hostname](http://www.nightscout.info/wp-content/uploads/2015/04/bridge_webhost.png)

9. Scroll down and click the purple **Deploy for Free** button.
![Deploy for Free](http://www.nightscout.info/wp-content/uploads/2015/04/heroku_setupDeploy-for-Free.png)

10. After your bridge has deployed, click the **Make your first edit** link at the bottom of the page. (Note: If you do not see a **Make your first edit** link, but instead see a link to **Manage App,** click that.)

11. Click on the Resources tab, then press the **Edit** button to the right of where it says "Dynos".
![Dynos Edit](http://www.nightscout.info/wp-content/uploads/2015/04/bridge_dynos0.png)

12. Slide the slider from 0 to 1 dyno, then press Save.
![Dynos Save](http://www.nightscout.info/wp-content/uploads/2015/04/bridge_dynos1.png)

#### Verify Operation 

Nightscout requires at least three value BG readings to display data.  If you are deploying a brand new website with your bridge, expect to wait 15 minutes before you see data.  If you're re-using an existing website that has recent BG data, you may only need to wait a few minutes.  Once you verify that your website is showing current data, you are done.

#### More information

See the [README][repo] for details about additional variables you can set to control how your bridge operates.