# Android Testing with DeviceRunners CLI

This guide covers testing Android applications using the DeviceRunners CLI tool.

## Running Tests

The DeviceRunners CLI tool provides a comprehensive test workflow that handles installation, execution, and cleanup automatically.

1. Build the app package for testing:  
   ```bash
   dotnet publish <path/to/app.csproj> -r <runtime-identifier> -f net9.0-android -c Release
   ```

2. Run the tests:  
   ```bash
   device-runners android test --app <path/to/app.apk> --results-directory <path/to/output>
   ```

3. View test results:  
   ```bash
   <path/to/output>/TestResults.xml
   <path/to/output>/logcat.txt
   ```

## Complete Example

To build and test the app at the path `sample/SampleMauiApp/SampleMauiApp.csproj`:

```bash
# Build the test app
dotnet publish sample/SampleMauiApp/SampleMauiApp.csproj \
  -f net9.0-android \
  -r android-x64 \
  -c Release

# Run tests
device-runners android test \
  --app sample/SampleMauiApp/bin/Release/net9.0-android/android-arm64/publish/com.companyname.samplemauiapp-Signed.apk \
  --results-directory artifacts/test-results

# Test result files will be:
# - artifacts/test-results/TestResults.xml
# - artifacts/test-results/logcat.txt
```
