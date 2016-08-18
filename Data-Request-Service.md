# Data Request Service
Data Request Service is a generic service for making HTTP requests. It combines the convenience of making simple requests with one method call and the power of customizing requests with a request builder.

Features include:
* Single-call data requests, such as `GET` or `POST`;
* Customizable requests, including downloads and multipart, using a builder;
* Thread-safe: requests can be submitted from any thread, cliens can specify a queue where callbacks should be invoked;
* Security features like certificate pinning, unified policy for other services like streaming, and unsafe request making for resources that don't require protection;
* Full deserialization to type-safe models;
* Support for multiple MIME types; support for custom MIME type handlers coming up;
* Reachability tracking;
* Basic support for environment switching.

Data Request Service interface is defined in the `SEDataRequestService` protocol, the implementation is provided by the `SEDataRequestServiceImpl` class.

## Getting started with Data Request Service
Data request service requires an Environment Service - an object that implements `SEEnvironmentService` protocol. The only requirements to that object are that it returns a valid base URL for network requests and posts a notification if an environment changes. 
If environment switching is not required, Environment Service may just return a constant URL.
Now an instance of the data request service can be created - typically there is just one per application:
```objective-c
// Obtain an instance of environment service
id<SEEnvironmentService> environmentService = ...;
// Choose your session configuration
NSURLSessionConfiguration *sessionConfig = ...; 
// Choose certificate pinning type
SEDataRequestCertificatePinningType pinningType = ...; // None, certificate, public key
// Instantiate a data request service
id<SEDataRequestService> dataRequestService = [[SEDataRequestServiceImpl alloc] initWithEnvironmentService:environmentService sessionConfiguration:sessionConfig pinningType:pinningType applicationBackgroundDefault:NO];
```

## Making simple data requests
Simple data requests can be made using various convenience methods like `GET:...`, `POST:...` or `PUT:...`, for example:
```objective-c
id<SECancellableToken> requestToken = [dataRequestService GET:@"endpoint_path" parameters:@{ @"param": @"value" } success:^(id  _Nullable data, NSURLResponse * _Nonnull response) {
            // Handle successful response
        } failure:^(NSError * _Nonnull error) {
            // Handle failure
        } completionQueue:dispatch_get_main_queue()];
```
Request methods return a token that can be used to track or cancel a request later.
If the request above completes successfully, success callback is invoked with `data` deserialized to generic types based on MIME type. For example, for `application/json` it might be an instance of `NSDictionary`.

## Deserializing data to models
To deserialize a JSON response all the way to a type-safe model, a class of that model needs to conform to `SEDataRequestJSONDeserializable` protocol, as in the example below:
```objective-c
@interface MyDataModel : NSObject<SEDataRequestJSONDeserializable>
@end

@implementation MyDataModel
+ (nullable instancetype) deserializeFromJSON: (nonnull NSDictionary *) json
{
    // perform the deserialization
    return model;
}
@end
```
Then a request that will fully deserialize the response can be made:
```objective-c
id<SECancellableToken> requestToken = [dataRequestService GET:@"endpoint_path" parameters:@{ @"param": @"value" } deserializeToClass:[MyDataModel class]  success:^(id  _Nullable data, NSURLResponse * _Nonnull response) {
            // Handle successful response
        } failure:^(NSError * _Nonnull error) {
            // Handle failure
        } completionQueue:dispatch_get_main_queue()];
```
If this request succeeds, `data` returned in the callback is an instance of `MyDataModel` or an array of those instances if the JSON was an array.

## Downloading data
A download request is just a `GET` request that stores the data on disk as opposed to fetching the data in memory. Downloading data is useful for images, documents and other kinds of user content.
Here's how a download request looks like:
```objective-c
NSURL *localFileURL = ...; // obtain a local file URL - for example, in a documents directory.
id<SECancellableToken> requestToken = [dataRequestService download:@"content_path" parameters:@{...} saveAs:localFileURL success:^(id  _Nullable data, NSURLResponse * _Nonnull response) {
        // Handle successful response
    } failure:^(NSError * _Nonnull error) {
        // Handle failure
    } progress:^(int64_t bytesWritten, int64_t totalBytesWritten, int64_t totalBytesExpected) {
        // handle progress if needed 
    } completionQueue:dispatch_get_main_queue()];
```

## Building more complex requests
When a data request requires more fine-grained settings, data request builder can be used.
### 1. Create a request builder:
```objective-c
id<SEDataRequestBuilder> builder = [dataRequestService createRequestBuilder];
```
### 2. Define required request attributes, such as method and callbacks:
```objective-c
id<SEDataRequestCustomizer> request = [builder POST:@"endpoint_path" success:^(id  _Nullable data, NSURLResponse * _Nonnull response) {
        // handle successful response, same way as with simple requests
    } failure:^(NSError * _Nonnull error) {
        // handle error
    } completionQueue:dispatch_get_main_queue()]
```
### 3. Customize the request parameters. A few examples:
* Set model class to deserialize the response (works the same way as with simple methods).
```objective-c
[request setDeserializeClass:[MyDataModel class]];
```
* Set content encoding
```objective-c
[request setContentEncoding:encoding];
```
* Set headers
```objective-c
[request setHTTPHeader:@"Header-value" forkey:@"Header-Name"];
```
* Set request body
```objective-c
[request setBodyParameters:@{ @"parameter": @"value" }];
```
* Attach multipart content
There are a few ways to attach multipart content, depending on content type.
For arbitrary data:
```objective-c
[request appendPartWithData:data name:@"part-name" fileName:@"file-name-or-nil" mimeType:@"application/pdf" error:&error];
```
For JSON content:
```objective-c
[request appendPartWithJSON:json name:@"part-name" error:&error];
```
For files on device:
```objective-c
NSURL *fileURL = ...; // local file URL
[request appendPartWithFileURL:fileURL name:@"part-name" error:&error];
```
### 4. Submit the request
Use either
```objective-c
id<SECancellableToken> requestToken = [request submit];
```
or
```objective-c
id<SECancellableToken> requestToken = [request submitAsUpload:YES];
```
First version determines how to send a request (as an upload or not) on its own. The second allows specifying it explicitly.
Upload requests are only supported for methods that have body (`POST` and `PUT`), and theoretically can be used with a background session.
