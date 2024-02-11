## Overview
This class is the default export from `"video-creator/render"`, and is used for creating the frames of video and handing them over to a [`VideoCreator`](https://github.com/Koobol/video-creator/wiki/VideoCreator-Element-Reference).



## Extended Methods
These methods are to be overridden by the user.


### `setup()`
This method will be called before the first frame of video, and should be used for initializing properties. Most of the time you should not extend `constructor()` and instead extend `setup()`, because when extending `constructor()` you have to pass the init object to `super()`. You do not however, unlike `draw()`, have to extend `setup()`.

You may also define this as an async function and the program will wait until it resolves before calling `draw()`.


### `draw()`
This method will be called for every frame of video. Every time after `draw()` is called the current state of `canvas` will be saved as a frame and will then be cleared.

You MUST extend this method, leaving it will throw an error.

Make this method return `true` to stop rendering the video, otherwise it should return `false`. When `true` is returned, the current frame of video will not be saved.

You may define this as an async function and the program will wait until it resolves before calling it again.



## Built in Properties


### `canvas`
This read only property contains an `OffscreenCanvas` which can be drawn on to create frames of video.

The size of the canvas is the requested size of video and generally shouldn't be changed. However, changing the size won't break the video, and instead the video frames will be resized to fit exactly in the video frame.


### `frame`
This read only property contains the frame number that the video is on.


### `frameRate`
This read only property contains the frame rate that the video is being rendered at, and can be used in order to calculate how far to move things in between frames.


### `currentTime`

This read only property contains the current time of the video, in seconds.



## Media Methods
These methods are for retrieving media non-audio media.


### `getImage()`
Fetches the image from the requested `src`, and outputs it as an `ImageBitmap` which can be drawn onto the canvas.

#### Syntax
```
this.getImage(src)
```

#### Parameters
* `src` - A string or `URL` for where to get the image.

#### Return Value
A `Promise` that resolves to an `ImageBitmap`


### `getVideo()`
Fetches the requested parts of the video, and puts it into a [`Video`](#video) object.

WARNING: In its current state `getVideo` is very slow, so it is recommended to not use it very much during development.

#### Syntax
```
this.getVideo(src)
this.getVideo(src, start)
this.getVideo(src, start, end)
```

#### Parameters
* `src` - A string or `URL` for where to get the video.
* `start` - (optional) - Where to start the video clip from, in seconds.
* `end` - (optional) - Where to end the video clip at, in seconds.

#### Return Value
A `Promise` that resolves to a [`Video`](#video) object.



## Audio Methods
These methods are for retrieving and controlling audio.

### `playSound()`
Play the requested sound, starting at the current frame of the video.

#### Syntax
```
this.playSound(src)
this.playSound(src, options)
this.playSound(src, startAt)
```

#### Parameters
* `src` - The string or `URL` for where to get the sound.
* `options` (optional)
  * `startAt` (optional) - Where to start playing the audio from, in seconds.
  * `volume` (optional) - The initial volume of the sound, with 1 being normal and 0 being muted.
* `startAt` (optional) - Where to start playing the audio from, in seconds. This syntax is mostly around for backwards compatibility.

#### Return Value
A `symbol` that can be used to reference the sound later with other methods.


### `stopSound()`
Stop the requested sound.

#### Syntax
```
this.stopSound(sound)
```

#### Parameters
* sound - The symbol representing the sound that was returned by [`playSound()`](#playsound).


### `changeVolume()`
Change the volume of the requested sound.

#### Syntax
```
this.changeVolume(sound, volume)
```

#### Parameters
* `sound` - The symbol representing the sound that was returned by [`playSound()`](#playsound).
* `volume` - The new volume with 1 being normal and 0 being muted.



## Static Methods

### `render()`
Open the worker up to requests to render videos. This method should not be called on the base class, it is for extended classes.

#### Syntax
```
VideoSrc.render()
VideoSrc.render(oneTime)
```

#### Parameters
* oneTime (optional) - A boolean for whether or not to only render one request, can be used to have higher control over when the worker can accept requests, defaults to `false`.

#### Return Value
A `Promise` that resolves once it's done rendering.



## Supplementary Classes
These classes aren't a part of the `VideoSrc` class, but are used by it.

### Video
An object containing a video that was obtained with [`VideoSrc#getVideo()`](#getvideo).

#### Properties
* `frame` - The current frame of video as a number, changing it will pause the video.
* `currentTime` - The current time of video in seconds, changing it will pause the video.
* `playing` (read only) - Whether or not the video is playing as a boolean.
* `currentFrame` (read only) - An `ImageBitmap` representing the current frame of video, can be used to draw the video onto the canvas.
* `width` (read only) - The width of the video.
* `height` (read only) - The height of the video.
* `volume` - The volume of the video, with 1 being normal and 0 being muted.

#### Methods
* `play()` - Will start updating the video's `currentFrame` and play the video's audio.
* `pause()` - Will stop updating the video's `currentFrame` and pause the video's audio.