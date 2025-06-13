# macOS Testing with DeviceRunners CLI

This guide covers testing Mac Catalyst applications using the DeviceRunners CLI tool.

## Running Tests

The DeviceRunners CLI tool provides a comprehensive test workflow for Mac Catalyst applications that handles installation, execution, and cleanup automatically.

1. Build the app bundle for testing:  
   ```bash
   dotnet publish <path/to/app.csproj> -f net9.0-maccatalyst -r <runtime-identifier> -c Release
   ```

2. Run the tests:  
   ```bash
   device-runners macos test --app <path/to/app.app> --results-directory <path/to/output>
   ```

3. View test results in the output directory:  
   ```bash
   <path/to/output>/TestResults.xml
   ```

## Complete Example

To build and test the app at the path `sample/SampleMauiApp/SampleMauiApp.csproj` and get the test output at the path `artifacts` on Apple Silicon macOS:

```bash
# Build the test app
dotnet publish sample/SampleMauiApp/SampleMauiApp.csproj \
  -f net9.0-maccatalyst \
  -r maccatalyst-x64 \
  -c Release

# Find the app bundle
app_bundle=

# Run tests
device-runners macos test \
  --app sample/SampleMauiApp/bin/Debug/net9.0-maccatalyst/maccatalyst-arm64/SampleMauiApp.app \
  --results-directory artifacts/test-results

# Test result file will be: artifacts/test-results/TestResults.xml
```
