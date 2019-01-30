# Sending a message to a channel (Async)

```c#
using Slack.Api.CSharp.WebApi;

string accessToken = "xoxp-EXAMPLE-ACCESS-TOKEN";     
string channel = "D0PNCRP9N";
string message = "This is a test message!";

ISlackWebAPI slackWebAPI = new SlackWebAPI(); 

PostMessageOKResponse res = await slackWebAPI.Chat.PostMessageAsync(token: accessToken, text: message, channel: channel); 

```

# Using the JSON EventApi Wrapper Object in a .Net Controller

```c#
<pre>
using Slack.Api.CSharp.EventsApi;

namespace slackBot.Controllers
{
    [Route("events")]
    [ApiController]
    public class EventsController : ControllerBase
    {
        [HttpPost]
        public IActionResult Event([FromBody] <b>SlackEvent</b> request)
        {
             // DoSomething();
        }
    }
}
</pre>
```