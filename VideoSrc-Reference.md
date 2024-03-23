## Overview
This class is the default export from `"video-creator/render"`, and is used for creating the frames of video and handing them over to a [`VideoCreator`](https://github.com/Koobol/video-creator/wiki/VideoCreator-Element-Reference).

This class is meant to be extended with your own. You will then define chunks with that derived class, which will use your derived class as a global scope for all of the chunks in one video.



## Extended Methods
These methods are meant to be extended by the user.

If any of them are asynchronous, rendering will pause and wait for them to resolve.


### `beforeAnything()`
This method will be called when an entirely new video is generated and a new `VideoSrc` instance is created.


### `beforeSetup()`
This method will be called before every [video chunk's setup](#definechunk).


### `afterSetup()`
This method will be called after every [video chunk's setup](#definechunk).


### `beforeDraw()`
This method will be called before every frame of every [video chunk](#definechunk), right before the video chunk's draw function is called.


### `afterDraw()`
This method will be called after every frame of every [video chunk](#definechunk), right after the video chunk's draw function is called but before the frame is saved and the canvas is cleared.


### `afterRendered()`
This method will be called every time after a [video chunk](#definechunk) is done rendering and the information is about to be sent to the `VideoCreator`.



## Media Methods
These methods are for retrieving media.


### `getImage()`
Fetches the image from the requested `src`, and outputs it as an `ImageBitmap` which can be drawn onto the canvas.

#### Syntax
```
getImage(src)
```

#### Parameters
* `src` - A `string` or `URL` for where to get the image.

#### Return Value
A `Promise` that resolves to an `ImageBitmap`


### `getVideo()`
Fetches the requested parts of the video, and puts it into a [`Video`](#video) object.

_WARNING: In its current state `getVideo()` is very slow, so it is recommended to not use it very much during development._

#### Syntax
```
getVideo(src)
getVideo(src, options)
```

#### Parameters
* `src` - A string or `URL` for where to get the video.
* `options` (optional)
  * `start` (optional) - Where to start the video clip from, in seconds.
  * `end` (optional) - Where to end the video clip at, in seconds.
  * `volume` (optional) - The initial volume of the `Video`.

#### Return Value
A `Promise` that resolves to a [`Video`](#video) object.


### `playSound()`
Play the requested sound, starting at the current frame of the video.

#### Syntax
```
playSound(src)
playSound(src, options)
```

#### Parameters
* `src` - The string or `URL` for where to get the sound.
* `options` (optional)
  * `delay` (optional) - How much time before the sound is played, in seconds. Negative delays are allowed, however they cannot be used to start the sound before the start of the current chunk.
  * `offset` (optional) - How offset the sound is from its normal start, in seconds.
  * `duration` (optional) - How long to play the sound for, in seconds. If not specified will play entire sound.
  * `volume` (optional) - The initial volume of the sound, with 1 being normal and 0 being muted.
  * `loop` (optional) - Whether or not to loop the sound.
  * `loopStart` (optional) - When to start looping from, in seconds.
  * `loopEnd` (optional) - When to stop looping from, in seconds. If less than or equal to `loopStart` will loop over entire track.
  * `speed` (optional) - The initial speed of the sound.

#### Return Value
A [`Sound`](#sound) object representing the sound.



## Properties


### `canvas`
This read only property contains an `OffscreenCanvas` which can be drawn on to create frames of video.

The size of the canvas is the requested size of video and generally shouldn't be changed. However, changing the size won't break the video, and instead the video frames will be resized to fit exactly in the video frame.


### `width`
This read only property contains the width of the [`canvas`](#canvas).


### `height`
This read only property contains the height of the [`canvas`](#canvas).


### `data`
This read only property contains data sent from the main thread through [`VideoCreator#data`](https://github.com/Koobol/video-creator/wiki/VideoCreator-Element-Reference#data).


### `frame`
This read only property contains the frame number that the video is on.


### `currentTime`

This read only property contains the current time of the video, in seconds.


### `frameRate`
This read only property contains the frame rate that the video is being rendered at, and can be used in order to calculate how far to move things in between frames.


### `maxPixels`
The maximum amount of pixels that can be in one chunk at a time. If exceeded, will cut the rendering of the chunk short, log a warning to the console, and notify the main thread. Defaults to `1e9`.

Increasing the max pixel limit should be done with caution, as when single chunks are rendered with too much data the browser breaks really bad really fast.



## Static Methods


### `defineChunk()`
This function doesn't actually technically do anything, it's just meant to provide intellisense in case you want to define chunks not directly inside a [`render()`](#render) call, such as in a separate file. This method should not be called on the base class, it is for derived classes.

#### Syntax
```
VideoSrc.defineChunk(chunk)
```

#### Parameters
* `chunk` - A video chunk, which is a setup function which takes in an instance of your derived class and returns a draw function. The setup function will be called once when the chunk is about to be rendered. The draw function will be called for every frame of the chunk, and returns `true` when it's done rendering. If either the setup or draw function are asynchronous, rendering will wait for them to resolve.

#### Return Value
The passed in `chunk`.


### `render()`
Open the worker up to requests to render videos. This method should not be called on the base class, it is for derived classes.

#### Syntax
```
VideoSrc.render()
VideoSrc.render(chunks)
```

#### Parameters
* `chunks` (optional) - An array of the video chunks for the video, in the order they will be used to render the video. See [`defineChunk()`](#definechunk) for more details. Although technically optional, should always be defined as leaving undefined will render with the deprecated `setup()` and `draw()` methods, and not defining those either will cause an error.

#### Return Value
A `Promise` which will never resolve.



## Supplementary Classes
These classes aren't a part of the `VideoSrc` class, but are used by it.


### Sound
An object representing a sound created with [`playSound()`](#playsound).

#### Properties
* `startTime` (read only) - The time within the video chunk that the sound starts playing.
* `offset` (read only) - How offset the sound is from its normal start, in seconds.
* `duration` (read only) - How long the sound plays for, will be `null` if the entire sound is played. Does not update when `stop()` is called, only represents the initial value passed into `playSound()`.
* `stopTime` (read only) - The time within the video chunk that the sound will be stopped, due to a call to `stop()`. Will be `null` if `stop()` has not yet been called. Is not reflective of `duration`.
* `src` (read only) - A `URL` representing the source file of the sound.
* `loop` (read only) - Whether or not the sound is looping.
* `loopStart` (read only) - When the sound will start looping from.
* `loopEnd` (read only) - When the sound will stop looping from.
* `volume` - The volume of the sound, with 1 being normal and 0 being muted.
* `speed` - How fast the sound is playing compared to normal.

#### Methods
* `stop()` - Stops the sound. Can take in an optional `delay` parameter, in which case the sound will stop after the specified amount of seconds. Negative delays are allowed.
* `getVolumeAt()` - Takes in a `time` parameter, and returns what the `volume` of the sound is at that time within the video chunk.
* `getSpeedAt()` - Takes in a `time` parameter, and returns what the `speed` of the sound is at that time within the video chunk.


### Video
An object containing a video that was obtained with [`getVideo()`](#getvideo).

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