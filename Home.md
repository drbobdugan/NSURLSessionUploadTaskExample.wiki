## NSURLSessionUploadTaskExample

A minimized project that demonstrates how use NSURLSessionUploadTask.  The project has two major pieces:
- a python webserver program run on a host accessible to your iOS device
- an xcode project that will be deployed and run on your iOS device

The webserver program `postserver.py` should be run on a machine accessible to your iOS device.  The program will accept upload requests from your iOS device.  **NOTE:** You must edit the postserver.py program and modify the `SERVERID` and `PORT` variables to configure them for the machine you are running the program on.  DO NOT USE `localhost` or `127.0.0.1` as the `SERVERID` instead use the name of the machine (e.g. `bowsprit`) or the IP address of the machine (e.g. `10.157.239.129`).  A run of the program looks like this (after receiving an upload request from your iOS device):
<pre>
bdugan$ python pushserver.py 
Fri Oct 30 12:15:06 2015 Server STARTS with id: bowsprit port: 42000.  Use <ctrl-c> to stop.
POST request received headers:
Host: 10.157.239.129:42000
Accept-Encoding: gzip, deflate
Content-Type: application/octet-stream
Content-Length: 11660088
Accept-Language: en-us
Accept: */*
Connection: keep-alive
User-Agent: NSURLSessionUploadTaskExample/1 CFNetwork/711.5.6 Darwin/14.0.0
START read of: 11660088  bytes.
END read.
10.157.239.121 - - [30/Oct/2015 12:15:21] "POST / HTTP/1.1" 200 -
</pre>

The xcode project should be imported into xcode and can be run from xcode (lots of good debugging feedback) or standalone after deployed to an iOS device. After downloading, building, deploying, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionUploadTaskExample/NSURLSessionUploadTaskScreenshot.png" height=500/>

- `Domain/IP`: enter the domain name or IP address of the web server you will upload the file to
- `Port`: the port that the web server is listening to
- `State`: Ready, Uploading
- `Upload%`: percent of file uploaded (0-100)
- `Time(s)`: time elapsed since `Start Upload` button pressed
- `Start Upload`: begins upload

Once the `Start Upload` button is pressed the upload task runs in the application's **foreground**.  While application is in foreground -> periodically updates upload status via `NSURLSessionTaskDelegate -> URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:`

While application is in background and suspended (e.g. press the home button and swipe to another application) -> iOS moves the upload task to a separate process from the application, this process will continue to execute the upload.  While application is suspended `NSURLSessionTaskDelegate -> URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:` will no longer be called so any upload progress mechanism you put in place in this method **will not work** (for example `NSLog()` outputs to the console).  If however the application is moved from the background state -> foreground state during the download then this method will again be called periodically.

To get feedback about the download you can use a network proxy via OSX terminal window command `rvictl -s [your ios device UDID]` and Wireshark (on network device rvi0) to watch network traffic you can see the upload is occurring.  Tell Wireshark to filter only traffic between the phone, the ip address of the server you are uploading the document to, and the port the server is listening on:
<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionUploadTaskExample/Wireshark.png"/>

When you see the HTTP Response (200) and fin,ack (from the upload task running on the ios device) appear in the Wireshark capture the upload is complete.

Once the upload is complete, your application will be moved from the suspended state to actively running in the background.  There are several delegate methods that will be invoked while the application is still in the background (in this order):

- via `NSURLSessionTaskDelegate -> URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:` some calls to this method that were not processed before application went into the background may be called
- via `NSURLSessionTaskDelegate: -> URLSession:dataTask:didReceiveData:`
- via `NSURLSessionTaskDelegate -> NSURLSession:task:didCompleteWithError:`
- via `NSURLSessionDelegate -> :URLSessionDidFinishEventsForBackgroundURLSession:`
- iOS gives the application 30 seconds TOTAL to handle end of download in the background before suspending the application

If the upload completes while the application is in the foreground only the following methods will be called (in this order):
- via `URLSession:dataTask:didReceiveData: -> URLSession:dataTask:didReceiveData:`
- via `NSURLSessionTaskDelegate -> NSURLSession:task:didCompleteWithError:`

You should see final output that looks something like this:

    2015-10-30 10:28:46.724 NSURLSessionUploadTaskExample[530:143531] State: Background, BackgroundTimeRemaining: 29.767575
    2015-10-30 10:28:46.725 NSURLSessionUploadTaskExample[530:143531] -[ViewController URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:] bytesSent = 6784, totalBytesSent: 3061072, totalBytesExpectedToSend: 11660088, progress 26.253, time (s): 15.6
    2015-10-30 10:28:46.728 NSURLSessionUploadTaskExample[530:143531] State: Background, BackgroundTimeRemaining: 29.764106
    2015-10-30 10:28:46.729 NSURLSessionUploadTaskExample[530:143531] -[ViewController URLSession:task:didSendBodyData:totalBytesSent:totalBytesExpectedToSend:] bytesSent = 6784, totalBytesSent: 3067856, totalBytesExpectedToSend: 11660088, progress 26.311, time (s): 15.6
    2015-10-30 10:28:46.731 NSURLSessionUploadTaskExample[530:143531] State: Background, BackgroundTimeRemaining: 29.760846
    2015-10-30 10:28:46.732 NSURLSessionUploadTaskExample[530:143530] -[ViewController URLSession:dataTask:didReceiveData:]: &lt;html&gt;&lt;head&gt;&lt;title&gt;POST RESPONSE&lt;/title&gt;&lt;/head&gt;&lt;body&gt;&lt;p&gt;The file was uploaded.&lt;/p&gt;&lt;/body&gt;&lt;/html&gt;
    2015-10-30 10:28:46.734 NSURLSessionUploadTaskExample[530:143530] State: Background, BackgroundTimeRemaining: 29.757716
    2015-10-30 10:28:46.735 NSURLSessionUploadTaskExample[530:143531] -[ViewController URLSession:task:didCompleteWithError:] succeeded with response: <NSHTTPURLResponse: 0x1565c170> { URL: http://10.157.239.129:42000/ } { status code: 200, headers {
    "Content-Length" = 96;
    "Content-Type" = "text/html";
    Date = "Fri, 30 Oct 2015 14:28:45 GMT";
    Server = "BaseHTTP/0.3 Python/2.7.10";
} }
    2015-10-30 10:28:46.738 NSURLSessionUploadTaskExample[530:143531] State: Background, BackgroundTimeRemaining: 29.754175
    2015-10-30 10:28:46.739 NSURLSessionUploadTaskExample[530:143531] -[ViewController URLSessionDidFinishEventsForBackgroundURLSession:]
    2015-10-30 10:28:46.741 NSURLSessionUploadTaskExample[530:143531] State: Background, BackgroundTimeRemaining: 29.750994
