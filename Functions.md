dude what are you doing your supposed to click on the arrows on the side


# ViewerCounts
The ViewerCounts class provides methods to fetch and analyze viewer count data from webchnl.


Constructor: 
`ViewerCounts(base_url: str = "https://webchnl.live/api")`


Parameters:
`base_url` (String. Optional. im not sure why you would need this but yeah)


Method things:
`get_all_channels()`


Gets every webchannel with their view count.


`channels = viewer_client.get_all_channels()`


`get_all_channels()` returns:


`List[Channel]` |  List of webchannels with viewer data


`get_all_channels()` Raises:


`requests.RequestException` | if webchnl api fails.


`json.JSONDecodeError` | for requests things. if received data isnt JSON.