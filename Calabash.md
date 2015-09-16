## Overview ##
Makes strong use of accessibility components. i.e. 
```objective-c
[object accessibilityLabel];
```

To assist in finding application components:
```bash
calabash-ios console
```

Assuming you have already built the project with the calabash server. Then ```start_test_server_in_background``` will launch the app for you.

Use the query command to determine what component names are. ```query "view"``` is a good way to get started as it will list every component that is a descendant of UIView (pretty much everything). Then you can determine how to narrow down the search. See Page 05 in the wiki linked below.

Example:

```bash
clutter@[13:35:45, Wed Sep 16] ~/projects/theWriteTrack (master) $ calabash-ios console
Running irb...
irb(main):001:0> start_test_server_in_background
Calabash::Cucumber::Launcher: Launch Method instruments
Log file: /var/folders/3t/47tqnc1n6tj4sppq09kcqvrc0000gn/T/run_loop20150916-96666-4fhpvu/run_loop.out
irb(main):002:0> query "view"
[
    [0] {
                       "alpha" => 1,
                     "enabled" => true,
                          "id" => nil,
                     "visible" => 1,
                       "frame" => {
                 "y" => 0,
                 "x" => 0,
             "width" => 568,
            "height" => 320
        },
        "accessibilityElement" => false,
                       "class" => "UIWindow",
                       "label" => nil,
                 "description" => "<UIWindow: 0x7fa47273d2b0; frame = (0 0; 568 320); gestureRecognizers = <NSArray: 0x7fa472738fc0>; layer = <UIWindowLayer: 0x7fa472739cd0>>",
                       "value" => nil,
                        "rect" => {
                   "y" => 0,
            "center_x" => 284,
            "center_y" => 160,
                   "x" => 0,
               "width" => 568,
              "height" => 320
        }
    },
    [1] {
                       "alpha" => 1,
                     "enabled" => true,
                          "id" => "Title Screen",
                     "visible" => 1,
                       "frame" => {
                 "y" => 0,
                 "x" => 0,
             "width" => 568,
            "height" => 320
        },
        "accessibilityElement" => true,
                       "class" => "SKView",
                       "label" => "Title Screen",
                 "description" => "<SKView: 0x7fa472b1e6a0; frame = (0 0; 568 320); autoresize = W+H; layer = <CAEAGLLayer: 0x7fa472b2e110>>",
                       "value" => nil,
                        "rect" => {
                   "y" => 0,
            "center_x" => 284,
            "center_y" => 160,
                   "x" => 0,
               "width" => 568,
              "height" => 320
        }
    }
]
irb(main):003:0> 
```

## Testing on a device ##
There are 3 environment variables to set

1. BUNDLE_ID="com.example.app_name"

2. DEVICE_TARGET="UDID_of_the_device"

3. DEVICE_ENDPOINT="http://ip_address_of_device:37265"

### Helpful Links: ###

http://praeclarum.org/post/73655359097/automated-ui-testing-with-cucumber-and-calabash

### Project Repo: ###

https://github.com/calabash/calabash-ios

https://github.com/calabash/calabash-ios/wiki/02-Predefined-steps

https://github.com/calabash/calabash-ios/wiki/05-Query-syntax

https://github.com/calabash/calabash-ios/wiki/07-Testing-on-physical-iDevices

### Documentation *(Core is probably most useful)*: ###

http://calabashapi.xamarin.com/ios/Calabash/Cucumber.html