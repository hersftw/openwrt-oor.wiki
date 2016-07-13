**User Manual**

If you want a fast and easy way to use multihoming at home, this are the steps you should follow. You will have to get the recommended router, download an installation image, upload it via the original router firmware, and finally install OpenWrt.

**Router Model**

This OpenWrt image is bounded to the Linksys WRT1200AC router, since it meets the requirements to support multihoming and to run the LISP architecture smoothly.

[[imgs/router1.jpg]]

Once you get your hands on it, connect your two internet cables to the ports shown below (Internet and Port 1), and connect a cable to your PC in any of the free ports left.

[[imgs/router2.jpg]]

**OpenWrt image**

The next step is downloading the image and prepare the router to load it. Head to this Github project page and download the **openwrt-oor.img** file.

Now turn on your router, open your preferred browser and navigate to **192.168.1.1**. You should see this screen:

[[imgs/linksys1.png]]

Click on the Connectivity link, on the left panel. It will take you to this configuration page:

[[imgs/linksys3.png]]

Here you have to use the Manual upload button. It will show you a standard file manager screen, where you will pick the previously downloaded file.

The router will then reboot itself and install OpenWrt on it. This installation may take some time, so don't panic. After it finishes, you can navigate to **192.168.1.1** again. Now you will see the web interface for OpenWrt. Mouse over the Network option and click **OOR Configuration**. The following page will be shown:

[[imgs/luci2.png]]

[[imgs/luci3.png]]

To fill this information up, contact with your LISP provider and they will send you the details. If you want to try LISP by yourself, the OOR team has a best-effort beta network you can join. Just email them saying that you want to try it out and they will tell you the necessary information.

After the form is filled up, click on Save & Apply. The OOR service will be restarted and you will be enjoying multihoming.