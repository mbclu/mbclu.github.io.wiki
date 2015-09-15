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

![Screen Shot 2015-09-15 at 7.52.46 AM.png](https://bitbucket.org/repo/MeaEpR/images/3303063336-Screen%20Shot%202015-09-15%20at%207.52.46%20AM.png)
## Testing on a device ##
There are 3 environment variables to set

1. BUNDLE_ID=<com.example.app_name>

2. DEVICE_TARGET=<UDID of the device>

3. DEVICE_ENDPOINT=<ip address of device>:

### Helpful Links: ###

http://praeclarum.org/post/73655359097/automated-ui-testing-with-cucumber-and-calabash

### Project Repo: ###

https://github.com/calabash/calabash-ios

https://github.com/calabash/calabash-ios/wiki/02-Predefined-steps

https://github.com/calabash/calabash-ios/wiki/05-Query-syntax

https://github.com/calabash/calabash-ios/wiki/07-Testing-on-physical-iDevices

### Documentation *(Core is probably most useful)*: ###

http://calabashapi.xamarin.com/ios/Calabash/Cucumber.html