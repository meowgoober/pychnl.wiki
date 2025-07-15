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

The `StreamURL` class handles stream URL extraction from webchnl.live using Selenium WebDriver.

#### Constructor

```python
StreamURL(headless: bool = True, timeout: int = 30)
```

**Parameters:**
- `headless` (bool, optional): Run browser in headless mode. Defaults to True.
- `timeout` (int, optional): Timeout in seconds for page loads and element waits. Defaults to 30.

#### Methods

##### `get_stream_url(channel_name: str)`

Get stream URL for a specific channel.

```python
with StreamURL() as stream_client:
    stream_info = stream_client.get_stream_url("spark")
```

**Parameters:**
- `channel_name` (str): Name of the channel to get stream URL for

**Returns:**
- `Optional[Dict[str, str]]`: Dictionary containing stream URLs and info, or None if failed

**Return Dictionary Keys:**
- `blob_url` (str): Browser blob URL for the stream
- `m3u8_url` (str): Direct M3U8 playlist URL
- `mp4_url` (str): Fallback MP4 URL
- `poster_url` (str): Poster image URL

##### `get_available_channels()`

Get list of available channels from the main page.

```python
with StreamURL() as stream_client:
    channels = stream_client.get_available_channels()
```

**Returns:**
- `list`: List of channel names

##### `close()`

Close the browser driver.

```python
stream_client.close()
```

#### context manager

The `StreamURL` class supports context manager usage for automatic cleanup:

```python
with StreamURL(headless=True) as stream_client:
    # Use stream_client here
    pass
# Driver is automatically closed
```

## example

### basic viewer count check

```python
from pychnl import ViewerCounts

viewer_client = ViewerCounts()

# get all channels
channels = viewer_client.get_all_channels()
print(f"Total channels: {len(channels)}")

# check specific webchannel
spark = viewer_client.get_channel_by_slug("spark")
if spark:
    if spark.is_online:
        print(f"Spark has {spark.viewers} viewers")
    else:
        print("Spark is offline")

# show summary
viewer_client.print_viewer_summary()
```

### stream url Extraction

```python
from pychnl import StreamURL

# Using context manager (recommended)
with StreamURL(headless=True) as stream_client:
    # Get available channels first
    channels = stream_client.get_available_channels()
    print(f"Available channels: {channels}")
    
    # Get stream info for a specific channel
    stream_info = stream_client.get_stream_url("spark")
    
    if stream_info:
        print("Stream URLs:")
        if "m3u8_url" in stream_info:
            print(f"  M3U8: {stream_info['m3u8_url']}")
        if "mp4_url" in stream_info:
            print(f"  MP4: {stream_info['mp4_url']}")
        if "poster_url" in stream_info:
            print(f"  Poster: {stream_info['poster_url']}")
    else:
        print("Failed to get stream info")
```

### combined usages

```python
from pychnl import ViewerCounts, StreamURL

# check which web channels are online
viewer_client = ViewerCounts()
online_channels = viewer_client.get_online_channels()

print(f"Online channels: {[ch.name for ch in online_channels]}")

# get stream URLs for online webchannels
with StreamURL() as stream_client:
    for channel in online_channels:
        stream_info = stream_client.get_stream_url(channel.name)
        if stream_info and "m3u8_url" in stream_info:
            print(f"{channel.name}: {stream_info['m3u8_url']}")
```

## error handling

### ViewerCounts errors

```python
from pychnl import ViewerCounts
import requests

viewer_client = ViewerCounts()

try:
    channels = viewer_client.get_all_channels()
except requests.RequestException as e:
    print(f"API request failed: {e}")
except json.JSONDecodeError as e:
    print(f"Invalid JSON response: {e}")
```

### streamurl errors

```python
from pychnl import StreamURL

with StreamURL() as stream_client:
    stream_info = stream_client.get_stream_url("nonexistent_channel")
    if stream_info is None:
        print("Channel not found or stream extraction failed")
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