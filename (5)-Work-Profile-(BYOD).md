# Work Profile (BYOD)

This is a common term used when describing a use case where an individual brings their personal Android device to work, and uses it for work-related activities or handles company data with it. 

Google defines this use case as the **Work Profile Solution Set**.

![Work Profile BYOD](https://res.cloudinary.com/thedancercodes/image/upload/v1572249857/LinkedIn%20Learning/Screenshot_2019-10-28_at_10.39.26.png)

* Here, we see your personal device with your profile, apps, and data. 
* With this solution set, the enterprise restricts its applications and data to a self-contained work profile on your device. 
* This profile is allocated by the device policy controller when the device is registered with the mobile device management system. 
* In this use case, even though the employee retains control over the device, the enterprise may desire to adjust the configurations of the applications installed in its profile.

 **NOTE: You can provide this kind of integration by including Managed Application Configuration support in your apps.**

## Mandatory features for a Mobile Device Management system to fulfill this solution set:
[1] **Work profile provisioning:** Users can provision a work profile after downloading and installing the device policy controller. 

[2] **Device password policy management:** The enterprise can set password policies for both the device and the work profile.

[3] **Security compliance enforcement:** Security compliance can be enforced before access to data is permitted, and this work data can be remotely wiped from the enterprise. 

[4] **Silent Application Management:** Applications can be installed, uninstalled, and updated silently. 

[5] **Managed application configuration:** Managed application configurations can be queried and set from the management console. 

> Here is a list of a few more Work Profile [mandatory features](https://developers.google.com/android/work/requirements/work-profile).