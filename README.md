# utach-tornado-layer
XPI extension for Iceraven/Firefox providing a WebKit compatibility layer and additional browser features

### Features
* Support for various WebKit events, including non-standard properties.
* Support for HEIC/HEIF image formats.
* HLS playback support via `ManagedMediaSource`.
* WebKit/Safari text rendering and body styling compatibility.
* Floating fullscreen button, along with virtual gamepad and on-screen keyboard controls for web apps.
* 

### Installation
1. Download Iceraven for Android.
2. Install the app.
3. Go to 'about:config'.
4. Search for 'xpinstall.signatures.required' and set it to "false".
5. Install the '.xpi' file.

### Enable WebGPU
Go to 'about:config' and set the following preferences to 'true':
* dom.webgpu.enabled
* gfx.webgpu.ignore-blocklist
