> [!CAUTION]
> Because MISO is a fork of OUDS,
> the design system toolbox app of MISO will be quite the same as the one of OUDS.
>
> Thus the MISO design toolbox app won't go to the App Store
> and maybe won't be available to TestFlight
> so as to not parasite or be considered as a copycat of the apps by Apple.

# Local builds

## On simulator

You can also build locally on simulators. 
You will have to use a macOS–powered computer supporting at least **Xcode 26** (i.e. **macOS Sequoia** or later). 
Then the [suitable version of Xcode must be downloaded](https://xcodereleases.com/) (see the which one [in the README](https://github.com/Orange-OpenSource/ouds-ios)) with all the needed SDK (we support iOS 15 at least). 
After that, [download the source code of the demo app using GitHub](https://github.com/pylapp/miso-ios-design-system-toolbox/) (clone or direct download if you want). 
Open the *DesignToolbox.xcworkspace* file using Xcode (located in *DesignToolbox* folder), then build on a simulator.

## On device

If you want to build on your own devices, you have two solutions.

### Use the current setup

1. Create your [Apple developer account](https://developer.apple.com/) if you don't have one
2. Ask one of the Apple team admin to add you (see below)
3. Register your device in the team ([to be listed there](https://developer.apple.com/account/resources/devices/list))

You will be then able to build in *debug mode* on your device.

### Use your setup

1. Create your [Apple developer account](https://developer.apple.com/) if you don't have one
2. Have an Apple team
3. Assign your team as the *Team* section for the *signing and capabilities* section in Xcode project
4. Use your own bundle identifier
5. Enjoy the certificates process to have the mobile provisioning profiles

