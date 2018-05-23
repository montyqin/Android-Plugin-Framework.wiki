# NeuLion Media Player for Android

Version 5.4.x - May 15, 2018

- [Introduction](#introduction)
- [Network Protocols](#network-protocols)
- [Project Setup](#project-setup)
- [Major Componenets](#major-components)
  - [VideoView](#videoview)
  - [VideoController](#videocontroller)
  - [Logging](#logging)
  - [Analytics](#analytics)
  - [Change Bitrate and AudioStream](#change-bitrate-and-audiostream)
  - [DRM Support] (#drm-support)
  - [Live Ad Stitching] (#live-ad-stitching)
- [Player Callbacks](#player-callbacks)
  - [Register callbacks](#register-callbacks)
  - [Set Callbacks](#set-callbacks)
  - [Get Time Watched in Milliseconds](#get-time-watched)
  - [Video Tracking Helper Class VideoPCTHelper](#video-tracking-helper)
  - [Cue Point Callback](#cue-point-callback)
- [Player Customization](#player-customization)
  - [Change Theme Color](#change-theme-color)
  - [UI Customization] (#ui-customization)


<a name="introduction"></a>
## Introduction

NeuLion Media Player is a library that manages and plays video/audio media in Android applications.  It provides customized interface controls for play, pause, position seeking, bitrate selection, etc.  It also integrates with NeuLion QoS, Google Analytics, Google Chromecast, FreeWheel preroll, etc. This document provides the instruction of how to use the library.

**Primary features:**

- Suport HTTP live streaming playback
- VOD, Live, Live DVR
- Support adaptive bitrate switching
- Compatible with Android 2.3+
- Support CC 608 (Closed Captioning)
- Freewheel pre and mid roll Ad substitution
- Support ID3

>***Note:*** Due to the OpenSSL issues on arm64 devices. Please use the following codes to ignore the arm64 so files.

- Add the following line into Project's gradle.properties     

```
android.useDeprecatedNdk=true
```

- add the following section into app's build.gradle

```
defaultConfig {
	applicationId "com.neulion.demo"
	minSdkVersion 14
	targetSdkVersion 24
	......
	ndk {
		abiFilters 'x86', 'armeabi-v7a'
		// if miniSdkVersion is 10, please use abiFilters 'x86', 'armeabi'
	}
}
```

<a name="network-protocols"></a>
## Network Protocols

The following streaming protocols are supported for audio and video playback:

- HTTP Progressive Download
- HLS - HTTP Live Streaming (M3U8)

<a name="project-setup"></a>
## Project Setup

- ### Step 1 Add the files

  - Copy the library file *'nlmediaplayer.aar'* to your project "libs" folder.
  - Copy *'m_license.txt'* to res/raw folder. This license is used for NLMediaPlayer, but the license only for the demo, if you want to use in your project, please ask NeuLion to create the m_license(Please send us your project's packagename)

  *See the image below:*

  ![Structure](images/structure.png)


- ### Step 2 Open full screen player

  - You can just use one class NLVideoplayerActivity to open default full screen player.

```
NLVideoPlayerActivity.open(context, uri);
```

Note: You can get streaming uri from NLService.


- ### Step 3 Advance Features

  If you want to define your current player layout or do other addtional things in callback event of player, you need to use the below classes:

  - [VideoView](#videoview)
  - [VideoController](#videocontroller)


<a name="major-components"></a>
## Major Componenets

<a name="videoview"></a>
### VideoView
  
See [com.neulion.media.control.VideoView](./javadoc/classcom_1_1neulion_1_1media_1_1control_1_1_video_view.html).

The VideoView is used for displaying videos (without controls).

Usage:

- Add the VideoView int the layout xml.

```
<com.neulion.media.control.VideoView
	android:id="@+id/video_view"
	android:layout_width="match_parent"
	android:layout_height="match_parent"/>
```

- Call openMedia()/releaseMedia() to start/stop the playback.

```
private VideoView mVideoView;
protected void onCreate(Bundle savedInstanceState) {
	...
	mVideoView = findViewById(R.id.video_view);
	mVideoView.openMedia(uri);
}

protected void onDestroy() {
	...
	mVideoView.releaseMedia();
}
```

- You will see a player **WITHOUT** controls.

  ![Structure](images/player_without_controls.png)


#### CommonVideoView

See [com.neulion.media.control.impl.CommonVideoView](./javadoc/classcom_1_1neulion_1_1media_1_1control_1_1impl_1_1_common_video_view.html).

CommonVideoView is a default implemention of VideoView, which supports custom attributes in the layout xml.

```
<com.neulion.media.control.impl.CommonVideoView
	xmlns:app="http://schemas.android.com/apk/res-auto"
	android:id="@+id/video_view"
	android:layout_width="match_parent"
	android:layout_height="match_parent"
	app:m_fullScreen="true"
	app:m_fullScreenOnLandscape="true"
	app:m_fullScreenOrientation="sensor_landscape"
	app:m_fullScreenSystemUiSupported="true">
```

1. ***m_fullScreen***
  
  *If true, the player will be shown in fullscreen mode.*

2. ***m_fullScreenOnLandscape***

  *If true, the player will goto fullscreen mode when the device orientation is landscape.*

3. ***m_fullScreenOrientation***

  *The orientation for fullscreen mode, values:*

  - *unspecified*
  - *sensor*
  - *sensor_landscape*
  - *landscape*
  - *reverse_landscape*

4. ***m_fullScreenSystemUiSupported***

  *If true, the system UI will be enabled in the fullscreen mode.*
  *Tips: for more information about system UI, please read this [article](http://developer.android.com/training/system-ui/index.html).*

<a name="videocontroller"></a>
### VideoController

See [com.neulion.media.control.VideoController](./javadoc/classcom_1_1neulion_1_1media_1_1control_1_1_video_controller.html)

The VideoController is a view containing controls for a VideoView. It is an abstract class, so you need to create a sub class and handle the [player lifecycle callbacks](#player-lifecycle-callbacks)  yourself (*for instance: onPrepared, onReleased...*).


#### Player Lifecycle Callbacks

1. onOpen()
  *Called when openMedia() called.*
2. onPreparing()
  *Called when the player starts preparing.*
3. onPrepared()
  *Called when the media file is ready for playback.*
4. onCompletion()
  *Called when the end of a media source is reached during playback.*
5. onError()
  *Called when error occurs.*
6. onReset()
  *Called when error occurs, surface destroyed, player released.*
9. onRelease();
  *Called when the releaseMedia() called.*


#### CommonVideoController

See [com.neulion.media.control.impl.CommonVideoController](./javadoc/classcom_1_1neulion_1_1media_1_1control_1_1impl_1_1_common_video_controller.html)

CommonVideoController is a default implemention of VideoController, which supports a lot of common features (*for instance: pause/resume controls, fullscreen controls...*).

Usage:

- Add the CommonVideoController as a child view of VideoView.
	
```
<com.neulion.media.control.impl.CommonVideoView
	android:id="@+id/video_view"
	android:layout_width="match_parent"
	android:layout_height="match_parent">
	
<include android:id="@+id/video_controller"
	layout="@layout/m_controller" />
	
</com.neulion.media.control.impl.CommonVideoView>
```

- Call openMedia()/releaseMedia() to start/stop the playback.

```
private VideoController mVideoController;
	
protected void onCreate(Bundle savedInstanceState) {
	...
	mVideoController = findViewById(R.id.video_controller);
	mVideoController.openMedia(uri);
}
	
protected void onDestroy() {
	...
	mVideoController.releaseMedia();
}
```

- You will see a player **WITH** controls.

  ![Structure](images/player_with_controls.png)

<a name="logging"></a>
### Logging

You can use [MediaLog](./javadoc/classcom_1_1neulion_1_1media_1_1control_1_1_media_log.html) to print logs.

```
MediaLog.setLogger(new DefaultMediaLogger("NeuPlayer"));
```

<a name="analytics"></a>
### Analytics

You can use [MediaAnalytics](./javadoc/interfacecom_1_1neulion_1_1media_1_1control_1_1_media_analytics.html) to track all events of player.

```
protected void onCreate(Bundle savedInstanceState) {
	...
	mVideoController.setMediaAnalytics(CustomMediaTracker.MEDIA_ANALYTICS);
	mVideoController.openMedia(uri);
}
	
...
	
static class CustomMediaTracker extends SimpleMediaTracker {
	static MediaAnalytics MEDIA_ANALYTICS = new MediaAnalytics() {
		public MediaTracker createTracker(MediaControl player) {
			final CustomMediaTracker tracker =  new CustomMediaTracker(player);
			tracker.startUpdatePosition();
			return tracker;
		}
	
		public void destroyTracker(MediaTracker tracker) {
			if (tracker instanceof CustomMediaTracker ) {
				((CustomMediaTracker) tracker).stopUpdatePosition();
			}
		}
	};
	
	public CustomMediaTracker(MediaControl player) {
		super(player);
	}
	
	public void trackOpen() {
		Log.d("CustomMediaTracker", "open");
	}
	
	protected void trackPositionUpdate(long currentPosition) {
		Log.d("CustomMediaTracker", "position update::" + currentPosition);
	}
	
	...
}
```

<a name="change-bitrate-and-audiostream"></a>
### Change Bitrate and AudioStream ###

To change the audio stream:

- Get all supported audio stream:
  - *MediaControl#setOnPreparedListener(OnPreparedListener l);*
  - *MediaControl#getBitrates();*
  - *MediaControl#getAudioStreams();*

```
private List<IdBitrate> mBitrates;
private List<IdLanguage> mLanguages;
...
mController.setOnPreparedListener(new OnPreparedListener() {
	public void onPrepared() {
		mBitrates = mController.getBitrates();
		mLanguages = mController.getAudioStreams();
	}
});
```

- Change the current bitrate and audio stream:
 - *MediaControl#switchBitrate(IdBitrate bitrate);*
 - *MediaControl#switchAudioStream(IdLanguage stream);*

<a name="drm-support"></a>
### DRM Support ###
>***Note***: DRM feature is supported in NLMediaPlayer 5.0.0 version

#### Online DRM
```
MediaRequest request = new MediaRequest(streamUrl);
request.setDRMLicense(licenseServerURL, drmToken);
commonVideoController.openMedia(request);
```

##### License Server URL

Get the license server url from NeuLion.

##### DRM Token

```
String drmToken = "bearer " + NLSPublishPointResponse.getDRMToken();
```

#### Download Offline DRM License
```
MediaRequest request = new MediaRequest(iDownloadInformation.getCompleteFilePath());

request.setDRMLicense(licenseServer, actionToken);
        
OfflineDRMManager.acquireDRMLicense(getActivity(), request, new OnAcquireLicenseListener()
{
    @Override
    public void onAcquired()
    {
    	//download license success
    	
    	MediaRequest request = new MediaRequest(iDownloadInformation.getCompleteFilePath());
    	
    	commonVideoController.openMedia(request);
    }

    @Override
    public void onError(int i, String s)
    {
        Toast.makeText(getActivity(), "ErrorCode=" + i + ", Message:" + s, Toast.LENGTH_LONG).show();
    }
});
```


<a name="live-ad-stitching"></a>
### Live Ad Stitching ###

#### Enable/Disable Ad Stitching
>Default is **DISABLED**. 
When the feature is enabled, if user click the Ad, NLMediaPlayer will open the system's browser.

Call the following code to enable/disable the feature when the App is launched.

```
DefaultMediaConfigurator configurator = DefaultMediaConfigurator.newVideoInstance(this);
configurator.setAdStitchingEnabled(enabled);
```

Enable/Disable Ad Stitching FullScreen Clickable

```
mVideoController.setAdStitchingFullScreenClickable(clickable);
```

#### Modify Default Ad Stitching Click Action

Default click action is open system's browser. NLMediaPlayer support custom click action by these codes.

```
mVideoController.setOnAdStitchingClickListener(new OnAdStitchingClickListener()
{
    @Override
    public void onAdClick(AdStitching ad)
    {
        //do something 
    }
});
```

<a name="player-callbacks"></a>
## Player Callbacks

NLMediaPlayer support media callback events, the app can use the callbacks to implememt video tracking.

The sample codes is how to track the following media events:

- Media Common Events: Video Start, Video Pause, Video Stop, Video Complete ...
- Media Percents Events: Video 25 Percent, Video 50 Percent, Video 75 Percent ...
- Media Time Watched  -- The total amount of time (in seconds) spent watching the content

>***Note***: the Media Percents/Time Watched Events should be compute by OnPositionUpdateListener. We also provide the sample codes for this.

<a name="register-callbacks"></a>
### Register callbacks
```
private long mPrepareMediaTimestamp;
private long mPausedTimeStamp;
private long mPausedDuration;

private void addNeuPlayerCallback()
{
    final VideoPCTHelper pctHelper = new VideoPCTHelper("25,50,75");
    mVideoController.setOnPreparedListener(new OnPreparedListener() {
        @Override
        public void onPrepared() {
            //Video Start
            mPrepareMediaTimestamp = SystemClock.uptimeMillis();
        }
    });

    mVideoController.setCallback(new SimpleCallback() {
        @Override
        public void onPause(boolean fromResume) {
            //Video Pause
            mPausedTimeStamp = SystemClock.uptimeMillis();
        }

        @Override
        public void onResume(boolean fromPause) {
            //Video Resume
            if (fromPause) {
                mPausedDuration += (SystemClock.uptimeMillis() - mPausedTimeStamp);
                mPausedTimeStamp = 0L;
            }
        }

        @Override
        public void onSeek(long seekPosition) {
            //Trigger Seek
            pctHelper.seek(seekPosition);
        }

        @Override
        public void onSeekCompleted() {
            //Seek Complete
            pctHelper.seekCompleted(mVideoController.getDuration());
        }
    });

    mVideoController.setOnErrorListener(new OnErrorListener() {
        @Override
        public void onError(CharSequence charSequence) {
            //Video Stop[Error]
        }
    });

    mVideoController.setOnCompletionListener(new OnCompletionListener() {
        @Override
        public void onCompletion() {
            //Video Complete
        }
    });

    mVideoController.addOnPositionUpdateListener(new OnPositionUpdateListener() {
        @Override
        public void onPositionUpdate(long l) {
            int event = pctHelper.update(mVideoController.getCurrentPosition(), mVideoController.getDuration());
            if (event != -1) {
                //Video 25/50/75 Percent
            }
        }
    });
}
```


<a name="set-callbacks"></a>
### Set Callbacks

```
mVideoController.setCallback(new SimpleCallback() {
	@Override
	public void onAudioStreamSwitched(IdLanguage stream) {
		// do somethings here.
	}
});
```

<a name="get-time-watched"></a>
### Get Time Watched in Milliseconds
```
private long getWatchedTime() {
    final long current = SystemClock.uptimeMillis();
    long tempPausedDuration = 0;
    if (mPausedTimeStamp > 0L) {
        tempPausedDuration = current - mPausedTimeStamp;
    }
    return (current - mPrepareMediaTimestamp - mPausedDuration - tempPausedDuration);
}
```

<a name="video-tracking-helper"></a>
### Video Tracking Helper Class VideoPCTHelper

```
public class VideoPCTHelper {
    private ArrayList<Integer> mTrackedList;
    private int[] mTrackEvents;
    private int mSeekPercent;
    private long mSeekPosition;

    //'VOD_MILESTONES': '25,50,75'
    public VideoPCTHelper(String settings) {
        String[] settingsArray = settings.split(",");
        mTrackEvents = new int[settingsArray.length];
        mTrackedList = new ArrayList<>(settings.length());
        for (int i = 0; i < settingsArray.length; i++) {
            mTrackEvents[i] = Integer.valueOf(settingsArray[i]);
        }
    }

    public void reset() {
        mSeekPercent = 0;
        mSeekPosition = 0;
        mTrackedList.clear();
    }

    public void seek(long position) {
        mSeekPosition = position;
    }

    public void seekCompleted(long duration) {
        mSeekPercent = duration != 0 ? ((int) (mSeekPosition * 100 / duration)) : 0;
        mSeekPosition = 0;
    }

    public int update(long position, long duration) {
        if (duration != 0 && mSeekPosition == 0) {
            int percent = (int) (position * 100 / duration);
            for (int event : mTrackEvents) {
                if (percent >= event && mSeekPercent <= event && !hasTracked(event)) {
                    mTrackedList.add(event);
                    return event;
                }
            }
        }
        return -1;
    }

    private boolean hasTracked(int percent) {
        for (Integer p : mTrackedList) {
            if (p == percent) {
                return true;
            }
        }
        return false;
    }
}
```

<a name="cue-point-callback"></a>
### Cue Point Callback

```
mVideoController.setOnCuePointEventListener(new OnCuePointEventListener() {
    @Override
    public void onCueOut() {
    	// add Cue-Out logic here
    }

    @Override
    public void onCueIn() {
    	// add Cue-In logic here
    }
});
```

<a name="player-customization"></a>
## Player Customization

<a name="change-theme-color"></a>
### Change Theme Color

The library provide auto tint views by Activitys's Theme. The library used **colorControlActivated** as major color.

add below code into the theme of your player activity

```xml
<item name="colorControlActivated">#FF0000</item>
```

Like this

![AndroidManifest.xml](images/colorControlActivated-AndroidManifest.jpg)

![Theme](images/colorControlActivated-theme.jpg)

Example:

- colorControlActivated -> #FF0000

    ![#FF0000](images/colorControlActivated-FF0000.png)

- colorControlActivated -> #00FF00

    ![#00FF00](images/colorControlActivated-00FF00.png)


<a name="button-background"></a>
### Buttons Background

- You can override the drawable ```m_button_background_state.xml``` to change the buttons background

    ![m_button_background_state.xml](images/m_button_background_state.xml.png)

- Or just override the color ```m_button_background``` and ```m_button_background_pressed```

    Copy below code to the folder ```res/colors.xml``` of your project, and define the color by yourself.

    ```xml
    <color name="m_button_background">#FF0000FF</color>
    <color name="m_button_background_pressed">#FFFFFF00</color>
    ```

    Like this:

    ![m_button_background](images/m_button_background.png)

    Example:

    - Use the coloe blue and yellow(pressed state)

        ```xml
        <color name="m_button_background">#FF0000FF</color> <!--blue-->
        <color name="m_button_background_pressed">#FFFFFF00</color> <!--yellow-->
        ```

        ![FF0000FF](images/m_button_background-FF0000FF.jpg)

    - Use the coloe green and darker gray(pressed state)

        ```xml
        <color name="m_button_background">#FF00FF00</color> <!--green-->
        <color name="m_button_background_pressed">#FFAAAAAA</color> <!--darker gray-->
        ```

        ![FF0000FF](images/m_button_background-FF00FF00.jpg)
        
<a name="ui-customization"></a>
### UI Customization

There are 2 ways to customize NLPlayer controller views, override layout or use the method ```findViewById()``` to get the views and customize.

#### 1. Override layouts

Copy layouts from NeuPlayer library to the layout folder of your app, then customize them, library layouts will be overrided.

Root layout:

```
NeuPlayer-x.x.x.aar/xxxx/res/layout/m_controller.xml
NeuPlayer-x.x.x.aar/xxxx/res/layout/m_controller_tablet.xml //for tablet UI
```

- Center play/pause button (Phone)

	```
	NeuPlayer-x.x.x.aar/xxxx/res/layout/m_controller_center_bar_panel_collapsed.xml
	```	

	 ![m_controller_center_bar_panel_collapsed.xml](images/center-play-pause-button.jpg)
	

- <a name="m_controller_center_bar_panel"></a>Fullscreen center buttons (Phone)

	```
	NeuPlayer-x.x.x.aar/xxxx/res/layout/m_controller_center_bar_panel.xml
	```	

	![m_controller_center_bar_panel.xml](images/center-buttons-fullscreen.jpg)

- Bottom play/pause button (Tablet)

	```
	NeuPlayer-x.x.x.aar/xxxx/res/layout/m_controller_bottom_bar_panel_tablet.xml
	```	

	 ![m_controller_bottom_bar_panel_tablet.xml](images/bottom-play-pause-button.jpg)
	

- Fullscreen center buttons (Tablet)

	```
	NeuPlayer-x.x.x.aar/xxxx/res/layout/m_controller_center_bar_panel.xml
	```	

	 ![m_controller_center_bar_panel.xml](images/center-buttons-fullscreen-tablet.jpg)
	

**Example**

1. Copy [NeuPlayer-x.x.x.aar/xxxx/res/layout/m\_controller\_center\_bar\_panel.xml](#m_controller_center_bar_panel) from the ```layout``` folder of NeuPlayer library.

	![m_controller_center_bar_panel.xml](images/override-center-bar.png)

2. Paste it to the ```res/layout``` folder of your app.

	![app/src/main/res/layout](images/app-layout.png)

3. Change attribute ```android:src="@drawable/m_rewind_state"``` of rewind button ```@+id/m_rewind``` to drawable ```drawable/new_rewind.png```

	> new_rewind.png -> ![drawable/new_rewind.png](images/new_rewind.png)

	![app/src/main/res/layout/m_controller_center_bar_panel.xml](images/change-button-rewind.png)

4. <a name="change-button-rewind-result"></a>Then controller will be like this:

	![Changed rewind icon](images/change-button-rewind-result.jpg)


#### 2. Use method ```findViewById()```

You can use method ```findViewById()``` to find views programmatically, then customize them.

Check the ids from the above layouts.

**Example**

```java
ImageButton rewindBtn = mVideoController.findViewById(R.id.m_rewind);
rewindBtn.setImageResource(R.drawable.new_rewind);
```

Then rewind button icon will be changed like [above](#change-button-rewind-result).
















	
	
