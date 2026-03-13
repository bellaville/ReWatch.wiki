# 1. Run the Web Application
- Follow the steps to run the web application found in the project's Readme.md

Note: To allow the watch to communicate with the locally run web environment, use this command to start flask
`flask run --host 0.0.0.0`

- The output of this command will give an web endpoint in the form of `http://192.168.0.190:5000`, copy this endpoint
# 2. Configure the Watch Build
- Navigate to `wearos/app/build.gradle.kts` and scroll to
<img width="1000" height="360" alt="image" src="https://github.com/user-attachments/assets/8709c634-2282-4386-bad0-90538da1d0b4" />

- Change the value of the endpoint with `// change this when debugging` to the copied endpoint (make sure there is a trailing `/`)
- Sync Gradle (should be a pop up telling you to sync)

# 3. Run the Watch app
- Make sure your virtual (or physical) device is running
- Click the run button in Android Studio

# Final Notes
The watch app will be connected with the local web app (make sure to go to the endpoint copied into the watch build files instead of localhost)