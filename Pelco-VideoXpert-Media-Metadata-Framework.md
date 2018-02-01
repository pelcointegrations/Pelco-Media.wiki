# _Welcome_
_Welcome to the Pelco VideoXpert Media Framework's wiki page. Here we will introduce the major components_
_of the framework and how to use it._

## _Examples_

_In the following section you will find several code examples to help you with your experience with the framework._
_It is recommended that you start with the first one and finish to the last._

### _Creating RTSP Clients_
In this section you will learn how to work with the framework's base level RTSP client.

```csharp
public class Program
{
  public static void Main(string[] args)
  {
    var uri = new Uri("rtsp://127.0.0.1:554/media/metadata/1");
    var creds = new Credentials("live_viewer", "pass");

    // Credentials are optional. Pass in null if they are not required.
    using (var client = new RtspClient(uri, creds))
    {
      // Send RTSP OPTIONS call to server.
      var response = CheckResponse(client.Request().Options());
      
      // Send RTSP DESCRIBE call to sever.
      response = CheckResponse(client.Request().Describe());
      
      // This will parse the returned Session description and return
      // any media descriptions(tracks) of type application/*.
      var filter = MimeType.ANY_APPLICATION;
      var tracks = MediaTracks.FromSdp(response.GetBodyAsSdp(), uri, filter);
      if (tracks.IsEmpty)
      {
        throw new Exception("No application tracks available");
      }

      // Setup new RTSP session on server.
      var transport = TransportHeader.CreateBuilder()
                                     .Type(TransportType.RtspInterleaved)
                                     .InterleavedChannels(0, 1)
                                     .Build();

      response = CheckResponse(client.Request.Uri(tracks[0].ControlUri)
                                             .Transport(transport)
                                             .SetUp());

      var session = response.Session;
      if (session == null)
      {
        throw new Exception("Server did not return session");
      }

      // Create MediaPipeline used for processing the data.
      var pipeline = MediaPipeline.CreateBuilder()
                                  .Source(client.GetChannelSource(0)) // Create source for receiving interleaved RTP
                                  .Transform(new DefaultRtpDepacketizer()) // Build metadata frames if fragmented
                                  .Sink(new Sink())
                                  .Build();

      pipeline.Start();

      // Send RTSP PLAY to server to start the flowing of data.
      // Here we will perform an async request and ignore the response.
      client.Request().PlayAsync((res) => { });

      // Peform stuff

      pipeline.Stop();
      
      // Send RTSP TEARDOWN to server.
      client.Request().TeardownAsync((res) => { });
    }
  }

  private RtspResponse CheckResponse(RtspResponse res)
  {
    var status = res.ResponseStatus;
    if (status.Code >= RtspResponse.Status.BadRequest.Code)
    {
      throw new RtspClientException($"Received response {status.Code} {status.ReasonPhrase}");
    }
  }

  private sealed class Sink : SinkBase
  {
     public override bool WriteBuffer(ByteBuffer buffer)
     {
       // Do something with the received buffer of data
       return true;
     }
  }
}
```