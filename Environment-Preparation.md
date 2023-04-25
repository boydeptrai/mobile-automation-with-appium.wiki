# Download and setup Android SDK command line tools ONLY
* ## Globally: C:\Android\sdk\
* ## User: C:\Users\<curent-username>\AppData\Local\Android\sdk\
* ## Extract the download file (it will be cmdline-tools)
* ## Under the extracted folder above create a new folder name tools and move  /bin and /lib to that new folder
* ## Copy the whole folder to the new location mentioned above

# Setup ANDROID_HOME and ANDROID_SDK_ROOT

# Using sdkmanager(from cmdline-tools/tool/bin) to download and install platform-tools and emulator
* ## sdkmanager platform-tools
* ### After this step we will see platform-tools and emulator folder under same location with cmdline-tools above
* ### Check adb command to make sure
* ## Extend PATH to have platform-tools, emulator, cmdline-tools/tool/bin

# Install Package for AVD (system-images,platform,build-tools)
* ## sdkmanager --list
* ## [sdkmanager "platforms;android-29" ](https://developer.android.com/studio/releases/platforms)
* ## sdkmanager "system-images;android-29;default;x86"
* ## [sdkmanager "build-tools;29.0.2"](https://developer.android.com/studio/releases/build-tools)

# Create AVD 
* ## avdmanager create avd --name android_29 --package "system-images;android-29;default;x86"

# Launch Emulator by using commandline tools
* ## emulator @android_29

# Enable Debugging Mode on device

# Setup on device