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

The `StreamURL` class handles stream URL extraction from webchnl.live using Selenium WebDriver with enhanced M3U8 detection capabilities.

#### Constructor

```python
StreamURL(headless: bool = True, timeout: int = 30)
```

**Parameters:**
- `headless` (bool, optional): Run browser in headless mode. Defaults to True.
- `timeout` (int, optional): Timeout in seconds for page loads and element waits. Defaults to 30.

#### Methods

##### `get_stream_info(channel_name: str)`

Get comprehensive stream information for a specific channel including all available formats and metadata with enhanced M3U8 detection.

```python
with StreamURL() as stream_client:
    stream_info = stream_client.get_stream_info("spark")
```

**Parameters:**
- `channel_name` (str): Name of the channel to get stream info for

**Returns:**
- `Optional[Dict[str, any]]`: Comprehensive dictionary containing all stream information, or None if failed

**Return Dictionary Keys:**
- `urls` (Dict[str, str]): Dictionary of stream URLs categorized by format:
  - `m3u8` (str): M3U8 playlist URL (with enhanced detection)
  - `mp4` (str): MP4 stream URL
  - `webm` (str): WebM stream URL
- `poster` (str): Poster image URL
- `blob_url` (str): Browser blob URL for the stream
- `sources` (List[Dict]): List of all source elements with their URLs and types
- `metadata` (Dict): Video element metadata (preload, autoplay, controls, etc.)
- `channel_name` (str): Name of the channel
- `extraction_time` (float): Unix timestamp of when info was extracted

**Enhanced M3U8 Detection:**
The function now includes multiple detection methods:
- MIME type detection (`application/x-mpegurl`, `application/vnd.apple.mpegurl`)
- File extension detection (`.m3u8`)
- URL pattern matching (`delta.webchnl.live` with `.m3u8`)
- Page source pattern matching as fallback
- JavaScript execution for additional source discovery

##### `get_stream_url(channel_name: str)` *(Legacy)*

Get stream URL for a specific channel in simplified format (maintained for backward compatibility).

```python
with StreamURL() as stream_client:
    stream_info = stream_client.get_stream_url("spark")
```

**Parameters:**
- `channel_name` (str): Name of the channel to get stream URL for

**Returns:**
- `Optional[Dict[str, str]]`: Dictionary containing stream URLs and info, or None if failed

**Return Dictionary Keys:**
- `m3u8` (str): M3U8 playlist URL
- `mp4` (str): MP4 stream URL
- `webm` (str): WebM stream URL
- `blob_url` (str): Browser blob URL for the stream
- `poster_url` (str): Poster image URL

##### `get_available_channels()`

Get list of available channels from the main page.

```python
with StreamURL() as stream_client:
    channels = stream_client.get_available_channels()
```

**Returns:**
- `List[str]`: List of channel names

##### `close()`

Close the browser driver.

```python
stream_client.close()
```

#### Context Manager

The `StreamURL` class supports context manager usage for automatic cleanup:

```python
with StreamURL(headless=True) as stream_client:
    # Use stream_client here
    pass
# Driver is automatically closed
```

#### Internal Methods

The class includes several internal methods for enhanced functionality:

- `_setup_driver()`: Sets up Chrome WebDriver with optimized options
- `_find_channel_button(channel_name)`: Locates channel buttons by name
- `_extract_stream_urls()`: Comprehensive URL extraction with multiple fallback methods
- `_extract_m3u8_from_page()`: Fallback M3U8 extraction from page source and JavaScript

## Examples

### Basic Viewer Count Check

```python
from pychnl import ViewerCounts

viewer_client = ViewerCounts()

# Get all channels
channels = viewer_client.get_all_channels()
print(f"Total channels: {len(channels)}")

# Check specific webchannel
spark = viewer_client.get_channel_by_slug("spark")
if spark:
    if spark.is_online:
        print(f"Spark has {spark.viewers} viewers")
    else:
        print("Spark is offline")

# Show summary
viewer_client.print_viewer_summary()
```

### Comprehensive Stream Information Extraction

```python
from pychnl import StreamURL

# Using context manager (recommended)
with StreamURL(headless=True) as stream_client:
    # Get available channels first
    channels = stream_client.get_available_channels()
    print(f"Available channels: {channels}")
    
    # Get comprehensive stream info for a specific channel
    stream_info = stream_client.get_stream_info("spark")
    
    if stream_info:
        print(f"Channel: {stream_info['channel_name']}")
        print(f"Poster: {stream_info.get('poster', 'N/A')}")
        print(f"Blob URL: {stream_info.get('blob_url', 'N/A')}")
        print(f"Extraction time: {stream_info.get('extraction_time', 'N/A')}")
        
        # Available stream formats
        print("Stream URLs:")
        for format_type, url in stream_info.get('urls', {}).items():
            print(f"  {format_type}: {url}")
        
        # All source elements
        print("All Sources:")
        for i, source in enumerate(stream_info.get('sources', [])):
            print(f"  Source {i+1}: {source['url']} (type: {source.get('type', 'N/A')})")
        
        # Video metadata
        print("Metadata:")
        metadata = stream_info.get('metadata', {})
        for key, value in metadata.items():
            if key == 'dimensions':
                print(f"  {key}: {value['width']}x{value['height']}")
            else:
                print(f"  {key}: {value}")
    else:
        print("Failed to get stream info")
```

### Legacy Stream URL Extraction

```python
from pychnl import StreamURL

# Using context manager (recommended)
with StreamURL(headless=True) as stream_client:
    # Get available channels first
    channels = stream_client.get_available_channels()
    print(f"Available channels: {channels}")
    
    # Get stream info for a specific channel (legacy format)
    stream_info = stream_client.get_stream_url("spark")
    
    if stream_info:
        print("Stream URLs:")
        if "m3u8" in stream_info:
            print(f"  M3U8: {stream_info['m3u8']}")
        if "mp4" in stream_info:
            print(f"  MP4: {stream_info['mp4']}")
        if "webm" in stream_info:
            print(f"  WebM: {stream_info['webm']}")
        if "blob_url" in stream_info:
            print(f"  Blob: {stream_info['blob_url']}")
        if "poster_url" in stream_info:
            print(f"  Poster: {stream_info['poster_url']}")
    else:
        print("Failed to get stream info")
```

### Combined Usage

```python
from pychnl import ViewerCounts, StreamURL

# Check which web channels are online
viewer_client = ViewerCounts()
online_channels = viewer_client.get_online_channels()

print(f"Online channels: {[ch.name for ch in online_channels]}")

# Get comprehensive stream info for online webchannels
with StreamURL() as stream_client:
    for channel in online_channels:
        stream_info = stream_client.get_stream_info(channel.name)
        if stream_info and stream_info.get('urls', {}).get('m3u8'):
            print(f"{channel.name}: {stream_info['urls']['m3u8']}")
```

### Advanced Usage with Stream Format Selection

```python
from pychnl import StreamURL

def get_best_stream_url(channel_name: str) -> str:
    """Get the best available stream URL for a channel"""
    with StreamURL() as stream_client:
        stream_info = stream_client.get_stream_info(channel_name)
        
        if not stream_info:
            return None
        
        urls = stream_info.get('urls', {})
        
        # Prefer M3U8 for adaptive streaming
        if 'm3u8' in urls:
            return urls['m3u8']
        # Fallback to MP4
        elif 'mp4' in urls:
            return urls['mp4']
        # WebM as alternative
        elif 'webm' in urls:
            return urls['webm']
        # Last resort: blob URL
        elif stream_info.get('blob_url'):
            return stream_info['blob_url']
        
        return None

# Usage
best_url = get_best_stream_url("spark")
if best_url:
    print(f"Best stream URL: {best_url}")
```

### Enhanced M3U8 Detection Example

```python
from pychnl import StreamURL

def test_m3u8_detection(channel_name: str):
    """Test the enhanced M3U8 detection capabilities"""
    with StreamURL(headless=True) as stream_client:
        print(f"Testing M3U8 detection for channel: {channel_name}")
        
        stream_info = stream_client.get_stream_info(channel_name)
        
        if stream_info:
            urls = stream_info.get('urls', {})
            sources = stream_info.get('sources', [])
            
            print(f"Found {len(sources)} source elements")
            
            if 'm3u8' in urls:
                print(f"✅ M3U8 URL detected: {urls['m3u8']}")
                
                # Check if it's from delta.webchnl.live
                if 'delta.webchnl.live' in urls['m3u8']:
                    print("✅ Confirmed delta.webchnl.live M3U8 URL")
                
            else:
                print("❌ M3U8 URL not found")
                
            # Show all sources for debugging
            print("\nAll detected sources:")
            for i, source in enumerate(sources):
                print(f"  {i+1}. {source['url']} (type: {source.get('type', 'unknown')})")
                
        else:
            print("❌ Failed to extract stream info")

# Test with a channel
test_m3u8_detection("spark")
```

## Error Handling

### ViewerCounts Errors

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

### StreamURL Errors

```python
from pychnl import StreamURL

with StreamURL() as stream_client:
    try:
        stream_info = stream_client.get_stream_info("nonexistent_channel")
        if stream_info is None:
            print("Channel not found or stream extraction failed")
    except Exception as e:
        print(f"Error during stream extraction: {e}")
```

### Timeout Handling

```python
from pychnl import StreamURL

# Increase timeout for slower connections
with StreamURL(headless=True, timeout=60) as stream_client:
    stream_info = stream_client.get_stream_info("spark")
    if stream_info:
        print("Stream info extracted successfully")
        
        # Check extraction time
        if 'extraction_time' in stream_info:
            import time
            elapsed = time.time() - stream_info['extraction_time']
            print(f"Extraction completed {elapsed:.2f} seconds ago")
    else:
        print("Failed to extract stream info (possibly timeout)")
```

### WebDriver Setup Errors

```python
from pychnl import StreamURL

try:
    with StreamURL(headless=True) as stream_client:
        channels = stream_client.get_available_channels()
        print(f"Available channels: {channels}")
except Exception as e:
    print(f"WebDriver setup failed: {e}")
    print("Make sure Chrome is installed and accessible")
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