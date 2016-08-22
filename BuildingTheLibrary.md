# Adding the Google APIs Objective-C Client Library for REST to a Project #

The Google APIs Objective-C Client Library includes the core library classes, along
with service-specific classes, such as for Google Calendar and Google Drive.

The core classes are provided as a built framework, suitable for inclusion in an
application bundle's Frameworks folder.

Alternatively, all of the library's sources may also be compiled directly into a
Mac or an iOS application.

Service-specific classes are provided in a separate folder for each service API.
They are not compiled into the library or framework with the core classes, so the
needed service class files should should be dragged into the application project.

**Use one of the following three approaches** to add the library to your
project.

## CocoaPods ###

If you are building from CocoaPods, just use the pod provided, `GoogleAPIClientForREST`. 

The `Core` subspec includes the common parts of the library. There is also a subspec
for each service API provided, such as Calendar and Drive. 
Your project can just depend on one or more service subspecs, and the core library files will
be built as well.

See the [podspec file](https://github.com/google/google-api-objectivec-client-for-rest/blob/master/GoogleAPIClientForREST.podspec)
for the subspec names.

The `GoogleAPIClientForREST` podspec does _not_ include a dependency on any
authentication support, if you plan on using an api that also needs authentication,
you'll either want to use [GTM OAuth2](https://github.com/google/gtm-oauth2) by
depending on `GTMOAuth2` also, or you can use something else like the
[Google Sign-In SDK](https://developers.google.com/identity/sign-in/ios/); see
their site for full information this.

## Linking to the Framework ##

To add the framework to an Xcode project, drag `GTLR.framework` to the project's
Linked Frameworks source group, then drag the GTLR framework from the Linked
Frameworks group folder to the Link Binary With Library phase inside of the
application target.

Drag the folder with the class files for the services needed by your
application, such as Calendar or Books, directly into your project.

For both debug and release builds of your application, add this define to your
project file:

> Preprocessor Macros: `GTLR_BUILT_AS_FRAMEWORK=1`

Application classes using the library should include the header for each
specific service, such as

```Objective-C
#import "GTLRCalendar.h"
```

To facilitate debugging, you may choose to include the GTLR.xcodeproj project
file either in an Xcode workspace for your application or directly in your
application project as a cross-project reference.  The example applications show
how to include a reference to the GTLR framework project file in an Xcode
project.

**_Tip_**: if Xcode's debugger is ignoring breakpoints set in the framework,
turn off the
["Load symbols lazily" option](http://developer.apple.com/mac/library/documentation/DeveloperTools/Conceptual/XcodeDebugging/150-Debugging_Preferences/debugging_preferences.html)
in Xcode's Debugging preferences.

**_Note:_** To support the OAuth 2 sign-in classes in the library, your
application will need to link to `Security.framework` and
`SystemConfiguration.framework`, as well as include the OAuth 2 controller's
`xib`.

## Compiling the Source Files Directly into an Application ##

Rather than link to the GTLR framework, you can compile the GTLR library sources
directly into your own project. 

To do this, find the library's
`GTLRCommon_Sources.m`, `Deps/GTLRNetworking_Sources.m`, and `Deps/GTLROAuth2_Sources.m` files,
and drag the files into your project's window.

Then add the library's source folders to the Header Search Paths entry of your
project's build settings: `Source`, `Source/Objects`, `Source/Utilities`,
`Deps/gtm-session-fetcher/Source`, `Deps/gtm-oauth2/Source`,
`Deps/gtm-oauth2/Source/Touch` (or `Deps/gtm-oauth2/Source/Mac`).

Also add to your project the sources files for the services needed by your
application, such as Calendar or Books. From the generated files folder, drag
into your project the service's sources (`.h` and `.m` files).

Application classes using the library should include the header for each
specific service, such as

```Objective-C
#import "GTLCalendar.h"
```

For just the Debug configuration of your project, add this compiler definition
to ensure that the library's debug-only code is included:

> Preprocessor Macros: `DEBUG=1`

Or, if the Preprocessor Macros setting is not available in your target's build
options, set the equivalent user-defined setting:

> `GCC_PREPROCESSOR_DEFINITIONS =-DDEBUG=1`

**_Note:_** To support the OAuth 2 sign-in classes in the library, your
application will need to link to `Security.framework` and
`SystemConfiguration.framework`, as well as include the OAuth 2 controller's
`xib`.


### ARC Compatibility ###

When the library source files are compiled directly into a project that has ARC
enabled, then ARC must be disabled specifically for only GTMOAuth2 source files.

**To disable ARC for source files in Xcode**, select the project and the
target in Xcode. Under the target "Build Phases" tab, expand the Compile Sources
build phase, select the library source files in the left column (Name), then
press Enter to open an edit field, and enter `-fno-objc-arc` into the right
column (Compiler Flags).
