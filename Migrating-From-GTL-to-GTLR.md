This is a quick overview of the steps for migrating an existing application from GTL ([older library](https://github.com/google/google-api-objectivec-client)) to GTLR (this library).

## Changes to Make to Your Project

Update your app project to use the the new library sources.

* If you are using CocoaPods, the new pod is _GoogleAPIClientForREST_ (replacing _GoogleAPIClient_).

* If you were manually adding the sources to your project, each service is now just three class files, so there is no longer a need for a _*\_Sources_ umbrella source file. Replace the files for the specific API service in your project. Query and Service class names now use a reversed pattern. For example, _GTL**Query**YouTube_ is now _GTLRYouTube**Query**_. 

* All of the class files for a service’s objects have been replaced with a single combined header and implementation, such as _GTLRYouTube**Objects.h/m**_.

## Changes to Make to Your Source Code

1. In your application sources, update the service name. They now have a reversed naming pattern. For example, _GTL**Service**YouTube_ is now _GTLRYouTube**Service**_.

1. In your application sources, replace object class names with their new names, typically by adding an underscore after the prefix: _**GTLYouTubeVideo** \*video = ..._ now is  _**GTLRYouTube_Video** \*video = ..._

1. In your application sources, replace query classes and methods with the appropriate class for the specific method. Each API method now creates a unique query class.

 For example, this old query:
 ```objective-c
 GTLQueryYouTube *query = 
     [GTLQueryYouTube queryForChannelsListWithPart:@"contentDetails"];
 ```
 now is
 ```objective-c
 GTLRYouTubeQuery_ChannelsList *query =
     [GTLRYouTubeQuery_ChannelsList queryWithPart:@"contentDetails"]; 
 ```
 To find the new query class to matching the old query method, search for the old Objective-C or server method name in the new headers. For this example, you would search the headers for _queryForChannelsListWithPart:_ or for _youtube.channels.list_

1. Pagination, retry, and uploadProgress properties which previously were set on the ticket are now set on the query’s `executionParameters` property prior to executing the query.

## Changes in Upload Support

Previously, uploading was always done with a chunked/resumable protocol, and by default with a background session fetcher. Now, the default is to use foreground fetchers for the chunks. 

In addition, small uploads can be done more quickly by using the non-chunked protocol, which sends the upload data as part of the first and only server request. 

The `GTLRUploadParameters` object has properties `shouldUploadWithSingleRequest` and `useBackgroundSession` to control these.

## Changes in Download Support

Previously, downloading files always required using a fetcher. Now, the library supports media download methods, both directly for small downloads (using `executeQuery:`) and indirectly for large downloads (using the service’s `requestForQuery:` method and a fetcher.)

## Changes in Surrogates Support

Surrogates are substitute classes created for JSON objects. Surrogates allow an app to add properties or methods to the object’s usual class. Surrogates for a service are set with a `setSurrogates:` method, but surrogates for a single query are now set using the query executionParameters property `objectClassResolver` and the service class’s `resolverWithKindMap:surrogates:` method.

## Changes for the Google Calendar API

Previously, date-time objects included a time zone that was non-standard for RFC3339 date-time strings, but still expected by Google Calendar. To specify a time zone now for the Google Calendar API, use `+[GTLRDateTime dateTimeWithDate:offsetMinutes:]`. For example, for the local time zone, the offsetMinutes parameter would be 
`[NSTimeZone localTimeZone].secondsFromGMT / 60`.

## New Library Features

* Supports media download APIs.
* Supports single-fetch upload of small files (in addition to chunked upload of large files) with the property `shouldUploadWithSingleRequest`.
* Automatic page accumulation (`shouldFetchNextPages`) and `NSFastEnumeration` now work with many more kinds of collection responses.
* The library headers and all generated interfaces now provide documentation with extensive Doxygen markup.

## `GTLRObject` Changes

To clarify the difference between things within the JSON and _User Properties_, `- (void)setProperty:(id)obj forKey:(NSString *)key;` and `- (id)propertyForKey:(NSString *)key;` were removed and replaced with a single `@property(nonatomic, strong) NSDictionary *userProperties;`.

## `GTLRCollectionObject` Changes

As mentioned above, there is expanded support for `NSFastEnumeration` on more objects.  As a result, we drop some apis that used to be on `GTLRCollectionObject`:

* `- (id)itemAtIndex:(NSUInteger)idx;` has been removed, but the objects still support index subscripting (`object[idx]`).

* The requirement that the objects within the collection had an `identifier` property meant there were a lot of objects we couldn't support `NSFastEnumeration` on, so the two apis that caused that requirement were removed: `- (id)itemForIdentifier:(NSString *)key;` and `- (void)resetIdentifierMap;`.  If you need that functionality, you can loop over the collection inspecting the identifier yourself.
  ```Objective-C
  for (GTLR_SOMETHING *item in object) {
    if ([identifier isEqual:item.identifier]) {
      // Found the identifier!
    }
  }
  ```
