# Corporate-Owned, Single-Use (COSU) Solution Set
* This is one of the most unique solution sets.

* This is a use case where an enterprise-owned device is configured to restrict user access to a very limited number of applications.

> NOTE: An enterprise will use this solution set if they need a device locked into a single experience

### COSU Examples:
1. A point-of-sale terminal
2. A self-serve kiosk for placing custom orders or obtaining a ticket number
3. Digital signage (interactive or not)

> NOTE: To implement support for this use case in your applications, you will need to enable Lock Task Mode. 

> It is also never a bad idea to include support for Managed Application Configurations, so an enterprise can customize this experience from their management console. 

### Mandatory Features:
There are Mandatory Features that must be integrated by a mobile device management system for their solution to be approved by Google.

[1] **DPC Identifier Provisioning:** The device policy controller must allow for provisioning using a DPC identifier during the initial setup of a device. 

[2] **DPC must be launcher application:** This DPC must also be set as the launcher application.

[3] **Security Compliance Enforcement:** It must enforce security compliance and restrict access to data.

[4] **Disable Safe Mode:** Prevent a user from booting into safe mode or circumventing it as the launcher.

[5] **System Update Deployment Management:** It must also enable admins to control system update policies. 

[6] **Lock Task Mode Configuration:** And one of the most important features for us, should allow admins to manage application lock task mode settings.

Here's a [reference](https://developers.google.com/android/work/requirements/dedicated-device) to more mandatory features.