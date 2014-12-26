By default, in Debug builds only, INTULocationManager will log info to the console when significant events occur. If you'd like to completely disable logging for INTULocationManager, you simply need to define the preprocessor macro `INTU_ENABLE_LOGGING=0` in the Build Settings of your app's target.

Here are the steps to do this:

### If you're using CocoaPods

At the end of your Podfile, add the following `post_install` hook:

    post_install do |installer_representation|
      installer_representation.project.targets.each do |target|
        if target.name == "Pods-INTULocationManager"
          target.build_configurations.each do |config|
            config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] ||= ['$(inherited)', 'INTU_ENABLE_LOGGING=0']
          end
        end
      end
    end

### If you've integrated the source code directly into your project

1. In Xcode, click on your Project
2. Click on the Target for your app
3. Click **Build Settings**
4. Find (or search) **Preprocessor Macros** under `Apple LLVM 6.0 - Preprocessing`
5. For all build configurations (Debug & Release) add the macro: `INTU_ENABLE_LOGGING=0`

Now, even in Debug builds, PureLayout will not log to the console.