By default, in Debug builds only, INTULocationManager will log info to the console when significant events occur. If you'd like to completely disable logging for INTULocationManager, you simply need to define the preprocessor macro `INTU_ENABLE_LOGGING=0` in the Build Settings of your app's target.

Here are the steps to do this:

1. In Xcode, click on your Project
2. Click on the Target for your App Extension
3. Click **Build Settings**
4. Find (or search) **Preprocessor Macros** under `Apple LLVM 6.0 - Preprocessing`
5. For all build configurations (Debug & Release) add the macro: `INTU_ENABLE_LOGGING=0`

Now, even in Debug builds, PureLayout will not log to the console.