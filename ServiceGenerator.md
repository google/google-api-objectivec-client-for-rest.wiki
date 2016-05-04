If you need to build the generator, the simplest way is to directly pull the code:

```shell
$ git clone --recursive \
    https://github.com/google/google-api-objectivec-client-for-rest.git
$ cd google-api-objectivec-client-for-rest/Source/Tools/ServiceGenerator
$ xcodebuild -project ServiceGenerator.xcodeproj -alltargets \
    -configuration Release build
```

With Xcode's default preferences, that will create a `build` directory next to the project file; and you will find the built generate as `build/Release/ServiceGenerator`.

For information on the options, invoke the generator with `--help`:

```Shell
$ ServiceGenerator --help
Usage: ServiceGenerator --outputDir PATH [FLAGS] [ARGS]

  Required Flags:

    --outputDir PATH
        The destination directory for writing the generated files.

  Optional Flags:

    --discoveryRootURL URL
        Instead of discovery's default base URL, use the specified base URL as
        the location to send the requests. This is useful for running against a
        custom or prerelease server.

    --apiLogDir DIR
        Write out a file into DIR for each JSON API description processed. These
        can be useful for reporting bugs if generation fails with an error.

    --httpLogDir PATH
        Turn on the HTTP fetcher logging and set it to write to PATH. This can
        be useful for diagnosing errors on discovery fetches.

    --generatePreferred
        Causes the list of services to be collected, and all preferred services
        to be generated.

    --httpHeader NAME:VALUE
        Causes the given NAME/VALUE pair to be added as an HTTP header on *all*
        HTTP requests made by the generator. Can be used repeatedly to provide
        additional header pairs.

    --formattedName SERVICE[:VERSION]=NAME
        Causes the given SERVICE:VERSION pair to override its service name in
        files, classes, etc. with NAME. If :VERSION is omitted the override is
        for any version of the service. Can be used repeatedly to provide
        several maps when generating a few things in a single run.

    --addServiceNameDir yes|no  Default: no
        Causes the generator to add a directory with the service name in the
        outputDir for the files. This is useful for generating multiple
        services.

    --removeUnknownFiles yes|no  Default: no
        By default, the generator will report unknown files in the output
        directory, as commonly happens when classes go away in a new API
        version. This option causes the generator to also remove the unknown
        files.

    --rootURLOverrides yes|no  Default: yes
        Causes any API root URL for a Google sandbox server to be replaced with
        the googleapis.com root instead.

    --messageFilter PATH
        A json file containing the the expected messages that should be
        suppressed during generation. The content is a dictionary with keys
        'INFO' and 'WARNING'; their values are lists of string with the message
        to filter away (exactly as it is reported during a run). Error message
        can not be filtered away.

    --auditJSON
        Causes the API's JSON to get audited for anything that isn't expected
        according to the discovery document.

    --guessFormattedNames
        If the API lacks a canonicalName, try guessing a formatted name from the
        API's title. NOTE: If the API later adds a canonicalName, it might not
        match the guessed name, causing changes in generated symbols, so
        usingthis option comes with some risk.

    --verbose
        Generate more verbose output. Can be used more than once.

    --brief
        Drops some of the common output to be less noisy.

  Arguments:

    Multiple arguments can be given on the command line.

    service:version
        The description of the given [service]/[version] pair is fetched and the
        files for it are generated. When using --generatePreferred, version can
        be '-' to skip generating the name service.

    http[s]://url/to/rest_description_json
        A URL to download containing the description of a service to generate.

    path/to/rest_description.json
        The path to a text file containing the description of a service to
        generate.
```
