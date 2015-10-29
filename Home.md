## NSURLSessionUploadTaskExample

A minimized project that demonstrates how use NSURLSessionUploadTask.  The project can be run from xcode (lots of good debugging feedback) or standalone. After downloading, building, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionUploadTaskExample/NSURLSessionUploadTaskScreenshot.png" height=500/>

- `Domain/IP`: enter the domain name or IP address of the web server you will upload the file to
- `Port`: the port that the web server is listening to
- `State`: Ready, Uploading
- `Upload%`: percent of file uploaded (0-100)
- `Time(s)`: time elapsed since `Start Upload` button pressed
- `Start Upload`: begins upload

Once the `Start Upload` button is pressed the upload task runs in the application's **foreground**.  While application is in foreground -> periodically updates upload status via `NSURLSessionTaskDelegate -> URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:`

While application is in background and suspended (e.g. press the home button and swipe to another application) -> iOS moves the upload task to a separate process from the application, this process will continue to execute the upload.  While application is suspended `NSURLSessionTaskDelegate -> URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:` will no longer be called so any upload progress mechanism you put in place in this method **will not work** (for example `NSLog()` outputs to the console).  If however the application is moved from the background state -> foreground state during the download then this method will again be called periodically.

To get feedback about the download you can use a network proxy via OSX terminal window command `rvictl -s [your ios device UDID]` and Wireshark (on network device rvi0) to watch network traffic you can see the upload is occurring.  I told Wireshark to filter only traffic between the phone, the ip address of the server I was uploading the document to, and the port the server was listening on:
<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionUploadTaskExample/Wireshark.png"/>

When I saw the HTTP Response (200) and fin,ack appear in the Wireshark capture I knew that the download was complete.

Once the download has completed, your application will be moved from the suspended state to actively running in the background.  There were several delegate methods that will be invoked your application while your application is still in the background (in this order):
- via `UIApplicationDelegate -> handleEventsForBackgroundURLSession` in AppDelegate which triggers the invocation of a `completionHandler()` method
- via 'NSURLSessionDownloadTaskDelegate -> URLSession:downloadTask:didFinishDownloadingToURL:'
- via `NSURLSessionTaskDelegate -> NSURLSession:task:didCompleteWithError:`
- via `NSURLSessionDelegate -> :URLSessionDidFinishEventsForBackgroundURLSession:`
- iOS gives the application 30 seconds TOTAL to handle end of download in the background before suspending the application

If the download completes while the application is in the foreground only the following methods will be called (in this order):
- via `NSURLSessionDownloadTaskDelegate -> URLSession:downloadTask:didFinishDownloadingToURL:`
- via `NSURLSessionTaskDelegate -> NSURLSession:task:didCompleteWithError:`

It is important to COPY the file you have downloaded from the download task cache `/Library/Caches/com.apple.nsurlsessiond/Downloads/[id]/CFNetworkDownload_...tmp` to a permanent location.  If you do not do this in `NSURLSessionDownloadTaskDelegate -> URLSession:downloadTask:didFinishDownloadingToURL:` then the file will be lost.  You can accomplish this with code like this (which moves the file from the download task Cache to the Documents directory):
<pre>
   // Prepare destination URL string
    NSArray *parts = [_URL.text componentsSeparatedByString:@"/"];
    NSString *filename = [parts lastObject];
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
    NSString *basePath = paths.firstObject;
    NSURL *destinationURL = [[NSURL alloc] initWithString:[NSString stringWithFormat:@"file:///private/%@/%@", basePath, filename]];
    
    // Move file from downloadTask cache to destinationURL
    NSError *error;
    if ([[NSFileManager defaultManager] moveItemAtURL:sourceURL toURL:destinationURL error:&error])
    {
        NSLog(@"Error during file move to Documents folder... %@",[error localizedDescription]);
    }
</pre>
