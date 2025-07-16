# [MAKE SURE TO INSTALL PYCHNL IN YOUR PROJECT FOLDER FIRST!](https://github.com/meowgoober/pychnl/wiki/Installing-pychnl)


## API Reference

### ViewerCounts

The `ViewerCounts` class provides methods to fetch and analyze viewer count data from the webchnl API.

#### Constructor

```python
ViewerCounts(base_url: str = "https://webchnl.live/api")
```

**Parameters:**
- `base_url` (str, optional): Base URL for the webchnl API. Defaults to "https://webchnl.live/api". i have no reason why you need this

#### Methods

##### `get_all_channels()`

Fetch all channels with their viewer counts.

```python
channels = viewer_client.get_all_channels()
```

**Returns:**
- `List[Channel]`: List of Channel objects with viewer data

**Raises:**
- `requests.RequestException`: If API request fails
- `json.JSONDecodeError`: If response is not valid JSON

##### `get_channel_by_slug(slug: str)`

Get a specific channel by its slug.

```python
channel = viewer_client.get_channel_by_slug("spark")
```

**Parameters:**
- `slug` (str): The channel slug to search for

**Returns:**
- `Optional[Channel]`: Channel object if found, None otherwise

##### `get_online_channels()`

Get only channels that are currently online.

```python
online_channels = viewer_client.get_online_channels()
```

**Returns:**
- `List[Channel]`: List of online channels

##### `get_offline_channels()`

Get only channels that are currently offline.

```python
offline_channels = viewer_client.get_offline_channels()
```

**Returns:**
- `List[Channel]`: List of offline channels

##### `get_total_viewers()`

Get total viewer count across all online channels.

```python
total = viewer_client.get_total_viewers()
```

**Returns:**
- `int`: Total number of viewers

##### `print_viewer_summary()`

Print a formatted summary of all channels and their viewer counts.

```python
viewer_client.print_viewer_summary()
```

**Output Example:**
```
WebChnl Viewer Count Summary
========================================
Total Channels: 17
Online Channels: 2
Total Viewers: 11

Channel Details:
----------------------------------------
spark                | ONLINE  | 10 viewers
EEL Channel          | ONLINE  | 1 viewers
2x2_English          | OFFLINE | offline
...
```

### Channel

The `Channel` class represents a webchnl channel with viewer information.

#### Constructor

```python
Channel(name: str, slug: str, viewers: int)
```

**Parameters:**
- `name` (str): Display name of the channel
- `slug` (str): URL slug of the channel
- `viewers` (int): Number of viewers (-1 means offline)

#### Properties

##### `is_online`

```python
if channel.is_online:
    print(f"{channel.name} is online")
```

**Returns:**
- `bool`: True if channel is online (viewers >= 0)

##### `is_offline`

```python
if channel.is_offline:
    print(f"{channel.name} is offline")
```

**Returns:**
- `bool`: True if channel is offline (viewers == -1)

### StreamURL

### StreamURL

The `StreamURL` class handles stream URL extraction from webchnl.live M3U playlist with comprehensive channel metadata parsing.

#### Constructor

```python
StreamURL(base_url: str = "https://webchnl.live/api")
```

**Parameters:**
- `base_url` (str, optional): Base URL for the webchnl API. Defaults to "https://webchnl.live/api".

#### Methods

##### `get_stream_channels()`

Get all available channels with their complete metadata from the M3U playlist.

```python
stream_client = StreamURL()
channels = stream_client.get_stream_channels()
```

**Returns:**
- `Dict[str, StreamChannel]`: Dictionary with channel names as keys and StreamChannel objects as values

**Raises:**
- `requests.RequestException`: If API request fails
- `ValueError`: If M3U parsing fails

##### `get_channel_by_name(channel_name: str)`

Get a specific channel by its name.

```python
stream_client = StreamURL()
channel = stream_client.get_channel_by_name("2x2_English")
```

**Parameters:**
- `channel_name` (str): The channel name to search for

**Returns:**
- `Optional[StreamChannel]`: StreamChannel object if found, None otherwise

##### `get_channel_by_id(tvg_id: str)`

Get a specific channel by its TVG ID.

```python
stream_client = StreamURL()
channel = stream_client.get_channel_by_id("2x2")
```

**Parameters:**
- `tvg_id` (str): The TVG ID to search for

**Returns:**
- `Optional[StreamChannel]`: StreamChannel object if found, None otherwise

##### `get_all_channel_names()`

Get list of all available channel names.

```python
stream_client = StreamURL()
channel_names = stream_client.get_all_channel_names()
```

**Returns:**
- `list`: List of channel names

##### `get_all_stream_urls()`

Get dictionary of all channel names and their stream URLs.

```python
stream_client = StreamURL()
stream_urls = stream_client.get_all_stream_urls()
```

**Returns:**
- `Dict[str, str]`: Dictionary with channel names as keys and stream URLs as values

##### `get_all_logos()`

Get dictionary of all channel names and their logo URLs.

```python
stream_client = StreamURL()
logos = stream_client.get_all_logos()
```

**Returns:**
- `Dict[str, str]`: Dictionary with channel names as keys and logo URLs as values

##### `print_channels_summary()`

Print a formatted summary of all channels with their metadata.

```python
stream_client = StreamURL()
stream_client.print_channels_summary()
```

#### StreamChannel Object

The `StreamChannel` dataclass represents a webchnl stream channel with the following attributes:

- `tvg_id` (str): Channel TVG ID
- `name` (str): Channel name
- `logo` (str): Channel logo URL
- `stream_url` (str): Channel stream URL

## Examples

### Basic Stream Channel Retrieval

```python
from pychnl.streamurl import StreamURL

stream_client = StreamURL()

# Get all channels
channels = stream_client.get_stream_channels()
print(f"Total channels: {len(channels)}")

# Get specific channel
channel = stream_client.get_channel_by_name("Bamro")
if channel:
    print(f"Channel: {channel.name}")
    print(f"Stream URL: {channel.stream_url}")
    print(f"Logo: {channel.logo}")

# Show summary
stream_client.print_channels_summary()
```

### Get All Stream URLs

```python
from pychnl.streamurl import StreamURL

stream_client = StreamURL()

# Get all stream URLs
stream_urls = stream_client.get_all_stream_urls()

for channel_name, stream_url in stream_urls.items():
    print(f"{channel_name}: {stream_url}")
```

### Get Channel Logos

```python
from pychnl.streamurl import StreamURL

stream_client = StreamURL()

# Get all logos
logos = stream_client.get_all_logos()

for channel_name, logo_url in logos.items():
    print(f"{channel_name}: {logo_url}")
```

### Search by TVG ID

```python
from pychnl.streamurl import StreamURL

stream_client = StreamURL()

# Find channel by TVG ID
channel = stream_client.get_channel_by_id("boomreborn")
if channel:
    print(f"Found channel: {channel.name}")
    print(f"Stream URL: {channel.stream_url}")
```

### Combined Usage with ViewerCounts

```python
from pychnl import ViewerCounts, StreamURL

# Check which channels are online
viewer_client = ViewerCounts()
online_channels = viewer_client.get_online_channels()

print(f"Online channels: {[ch.name for ch in online_channels]}")

# Get stream URLs for online channels
stream_client = StreamURL()
for channel in online_channels:
    stream_channel = stream_client.get_channel_by_name(channel.name)
    if stream_channel:
        print(f"{channel.name}: {stream_channel.stream_url}")
```

## Error Handling

```python
from pychnl.streamurl import StreamURL
import requests

stream_client = StreamURL()

try:
    channels = stream_client.get_stream_channels()
    print(f"Successfully loaded {len(channels)} channels")
except requests.RequestException as e:
    print(f"Failed to fetch M3U playlist: {e}")
except ValueError as e:
    print(f"Failed to parse M3U content: {e}")
```


## requirements

- python 3.6+
- requests
- selenium
- webdriver-manager

## notes

- the `StreamURL` class automatically downloads and manages the Chrome WebDriver
- stream URLs may be temporary and change frequently
- the library respects webchnl.live's structure and may need updates if the site changes
- use context managers with `StreamURL` to ensure proper cleanup of browser resources