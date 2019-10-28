# App Pinning & Lock Task Mode
When looking to lock an Android device into a particular application, there are few options to choose from. 

The two methods available for doing this are known as:
* App Pinning 
* Lock Task Mode 

> You can kind of think of these as two different flavors of the same feature.

### App Pinning
A feature that allows a user to put an application into a fullscreen mode that they can only exit by holding the back and overview buttons.
* This mode can be used by any application without any additional configuration.
* An enterprise might use this if they need to lock a device into an application briefly or to demonstrate something.

> NOTE: This is more security through obscurity though, and in a production managed environment, should be avoided.

### Lock Task Mode
* Lock Task Mode is unique from App Pinning because there is no way for a user to exit.
* This mode, however, must be controlled by a DPC running as device owner. 

> NOTE: Both of these methods are available to all devices running Marshmallow or above. 

To provide Lock Task Mode support in your application, we have just one thing to add. In our manifest file, we need to add a property to each activity we wish to enable Lock Task Mode for.

To see a list the possible values for this attribute(**android:lockTaskMode**), take a look at the [reference here](https://developer.android.com/reference/android/R.attr.html#lockTaskMode)


