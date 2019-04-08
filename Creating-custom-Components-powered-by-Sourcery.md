## Setting up your project for Cyanic

In order to connect your project with the Sourcery dependency of Cyanic, you must first define a two things in your project:

1. Create a directory to serve as the location where the Sourcery generated files are created.
2. Define a `.sourcery.yml` with the following configuration:
   ```yml
   sources:
     - Pods/Cyanic/Sources/Protocols
   templates:
     - Pods/Cyanic/Templates
   output:
     PATH/TO/YOUR_DIRECTORY
   args:
     "project": "YOUR_PROJECT_NAME"
   ```

With this configuration, you will now have access to Cyanic's predefined templates and defined annotations in the framework. Whenever you run `Pods/Sourcery/bin/sourcery`, your directory will generate/regenerate files.

## Creating Custom Components