# Work-Managed Device Solution Set

* In the instance that an Android device at work is the property of the enterprise, there are a couple of different solution sets that can be used; first of these being the work-managed device solution set.

* This is a use case where a device is owned by a business and used by an employee for work-related purposes. You will typically find that these devices are use

> NOTE: The Device Policy Controller is in Device Owner Mode.

* A work-managed device represents a use case very similar to the work profile solution set with the exception being that the device policy controller is in device owner mode and has control over the whole device. 
* This solution set is used by enterprises when they require tighter control on access to company data and permitted applications.

### Mandatory Features:
[1] **DPC Identifier Provisioning:** To be approved by Google with a solution set, a mobile device management system has to allow provision using a DPC identifier during the initial set up of a device. This identifier is a unique key that specifies what DPC should be used. 

[2] **Device Password Policy Management:** Ability to set password policies for the device.

[3] **Security Compliance Enforcement:** Ability to enforce security compliance and restrict access to data or remotely factory reset the device.

[4] **Silent Application Management:** Provide silent application management options. 

[5] **Managed Application Configuration:** Managed application configurations from the management console. 

For more details on these requirements, check out this [reference](https://developers.google.com/android/work/requirements/fully-managed-device).
