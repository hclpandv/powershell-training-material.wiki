<a name="top" />

[**HOME**](Home) » [**Modules**](training-modules) >> [**Trackers**](trackers)

## Contents

- 1 [PowerShell basics quick overview](basics-recap)
- 2 [Introduction to Scripting: Keywords and Statements with Real Time Tasks](keywords-statements)
  - 2.1 [If, Elseif, Else statement](#importing)
  - 2.2 [For Statement](#for-statement)
  - 2.3 [Switch Statements](#switch-statement)
  - 2.4 [ForEach statements](#for-each)
  - 2.5 [While Statements](#create-tracker)
  - 2.6 [Try Catch Finally statement ](#create-tracker)
  - 2.7 [Break and Continue statements](#create-tracker)
  - 2.6 [Throw and Trap Statements](#create-tracker)
  
- 3 [Adding extra data: the Subject class](#add-data)
  - 3.2 [`setUserId`](#set-user-id)
  - 3.3 [`setScreenResolution`](#set-screen-resolution)
  - 3.4 [`setViewport`](#set-viewport-dimensions)
  - 3.5 [`setColorDepth`](#set-color-depth)
  - 3.6 [`setTimezone`](#set-timezone)
  - 3.7 [`setLanguage`](#set-lang)
- 4 [Tracking specific events](#events)
  - 4.1 [Common](#common)
    - 4.1.1 [Custom contexts](#custom-contexts)
    - 4.1.2 [Optional timestamp argument](#tstamp-arg)
    - 4.1.3 [Tracker method return values](#return-values)
  - 4.2 [`trackPageView()`](#page-view)
  - 4.3 [`trackScreenView()`](#screen-view)
  - 4.4 [`trackEcommerceTransaction()`](#ecommerce-transaction)
    - 4.4.1 [`TransactionItem`](#ecommerce-transactionitem)
  - 4.5 [`trackStructuredEvent()`](#struct-event)
  - 4.6 [`trackUnstructuredEvent()`](#unstruct-event)
- 5 [Sending event: `Emitter`](#emitters)
  - 5.1 [Using a buffer](#buffer)
  - 5.2 [Choosing the HTTP method](#http-method)
  - 5.3 [Method of sending HTTP requests](#http-request)
  - 5.4 [Emitter callback](#http-callback)
- 6 [Payload](#payload)
  - 6.1 [Tracker Payload](#tracker-payload)
  - 6.2 [Schema Payload](#schema-payload)

<a name="overview" />

## 1. Overview

The [Snowplow Actionscript 3 (AS3) Tracker](https://github.com/snowplow/snowplow-actionscript3-tracker) allows you to track Snowplow events from a Flash movie, Flex application or Adobe AIR application.

The tracker should be straightforward to use if you are comfortable with AS3 development.

[Back to top](#top)

<a name="init" />

## 2 Initialization

Assuming you have completed the [Actionscript 3 Tracker Setup](./ActionScript3-Tracker-Setup) for your project, you are now ready to initialize the AS3 Tracker.

<a name="importing" />

### 2.1 Importing the module

Import the AS3 Tracker's classes into your AS3 code like so:

```java
import com.snowplowanalytics.snowplow.tracker.*;
import com.snowplowanalytics.snowplow.tracker.emitter.*;
import com.snowplowanalytics.snowplow.tracker.payload.*;
```

That's it - you are now ready to initialize a Tracker instance.

[Back to top](#top)

<a name="create-tracker" />

### 2.2 Creating a Tracker

To instantiate a tracker in your code simply instantiate the `Tracker` interface:

```java
Tracker(emitter:Emitter, namespace:String, appId:String, subject:Subject, stage:Stage = null, base64Encoded:Boolean = true)
```

For example:

```java
var t1:Tracker = new Tracker(emitter, "AF003", "cf", user1Subject, this.stage, true);
```

| **Argument Name** | **Description**                              |    **Required?**  |
|------------------:|:---------------------------------------------|:------------------|
| `emitter`         | The Emitter object you create                | Yes               |
| `namespace`       | The name of the Tracker instance             | Yes               |
| `appId`           | The application ID                           | Yes               |
| `subject`         | The Subject that defines a user              | No (default null) |
| `stage`           | The stage property of a DisplayObject        | No (Default null) |
| `base64Encoded`   | Whether to enable [base 64 encoding][base64] | No (Default true) |

<a name="emitter" />

#### 2.2.1 `emitter`

The emitter to which the tracker will send events. See [Emitters](#5-sending-event-emitter) for more on emitter configuration.

<a name="subject" />

#### 2.2.2 `subject`

The user which the Tracker will track. This should be an instance of the [Subject](#3-adding-extra-data-the-subject-class) class. You don't need to set this during Tracker construction; you can use the `Tracker.setSubject` method afterwards. In fact, you don't need to create a subject at all. If you don't, though, your events won't contain user-specific data such as timezone and language.


<a name="namespace" />

#### 2.2.3 `namespace`

If provided, the `namespace` argument will be attached to every event fired by the new tracker. This allows you to later identify which tracker fired which event if you have multiple trackers running.

<a name="app-id" />

#### 2.2.4 `appId`

The `appId` argument lets you set the application ID to any string.

<a name="base64" />

#### 2.2.5 `base64Encoded`

By default, unstructured events and custom contexts are encoded into Base64 to ensure that no data is lost or corrupted. You can turn encoding on or off using the Boolean `base64Encoded` argument.

[Back to top](#top)

<a name="set-platform" />

### 2.2.6 Change the tracker's platform with `setPlatform`

You can change the platform by calling:

```java
tracker.setPlatform("cnsl");
```

For a full list of supported platforms, please see the [[Snowplow Tracker Protocol]].

[Back to top](#top)

<a name="add-data" />

## 3. Adding extra data: the Subject class

You may have additional information about your application's environment, current user and so on, which you want to send to Snowplow with each event.

The Subject class has a set of `set...()` methods to attach extra data relating to the user to all tracked events:

* [`setUserId`](#set-user-id)
* [`setScreenResolution`](#set-screen-resolution)
* [`setViewport`](#set-viewport-dimensions)
* [`setColorDepth`](#set-color-depth)
* [`setTimezone`](#set-timezone)
* [`setLanguage`](#set-lang)

Here are some examples:

```java
s1.setUserID("Kevin Gleason");
s1.setLanguage("en-gb");
s1.setScreenResolution(1920, 1080);
```

After that, you can add your Subject to your Tracker like so:
```java
Tracker(emitter, namespace, appId, s1);
// OR
t1.setSubject(s1);
```

[Back to top](#top)

<a name="set-user-id" />

### 3.2 Set user ID with `setUserId`

You can set the user ID to any string:

```java
s1.setUserId( "{{USER ID}}" )
```

Example:

```java
s1.setUserId("alexd")
```

[Back to top](#top)

<a name="set-screen-resolution" />

### 3.3 Set screen resolution with `setScreenResolution`

If you wish to track the device's screen resolution, then you can pass this in to Snowplow too:

```java
t1.setScreenResolution( {{WIDTH}}, {{HEIGHT}} )
```

Both numbers should be positive integers; note the order is width followed by height. Example:

```java
t1.setScreenResolution(1366, 768)
```

You can get these values by referencing [flash.system.Capabilities.screenResolutionX][screenResolutionX] and [flash.system.Capabilities.screenResolutionY][screenResolutionY], although they will only reflect the dimensions of the main screen.

Alternatively, if your AS3 code has script access via [ExternalInterface][externalInterface], you can use Javascript to query these values from the browser or another player context.

[Back to top](#top)

<a name="set-viewport-dimensions" />

### 3.4 Set viewport dimensions with `setViewport`

If your AS3 code has access to the viewport dimensions (by calling Javascript code through [ExternalInterface][externalInterface]), then you can pass this in to Snowplow too:

```java
s.setViewport( {{WIDTH}}, {{HEIGHT}} )
```

Both numbers should be positive integers; note the order is width followed by height. Example:

```java
s.setViewport(300, 200)
```

[Back to top](#top)

<a name="set-color-depth" />

### 3.5 Set color depth with `setColorDepth`

If your AS3 code has access to the bit depth of the device's color palette for displaying images (by calling Javascript's screen.colorDepth via [ExternalInterface][externalInterface]), then you can pass this in to Snowplow too:

```java
s.setColorDepth( {{BITS PER PIXEL}} )
```

The number should be a positive integer, in bits per pixel. Example:

```java
s.setColorDepth(32)
```

[Back to top](#top)

<a name="set-timezone" />

### 3.6 Set timezone with `setTimezone`

This method lets you pass a user's timezone in to Snowplow:

```java
s.setTimezone( {{TIMEZONE}} )
```

The timezone should be a string:

```java
s.setTimezone("Europe/London")
```

[Back to top](#top)

<a name="set-lang" />

### 3.7 Set the language with `setLanguage`

This method lets you pass a user's language in to Snowplow:

```java
s.setLanguage( {{LANGUAGE}} )
```

The language should be a string:

```java
s.setLanguage('en')
```

[Back to top](#top)


<a name="events" />

## 4. Tracking specific events

Snowplow has been built to enable you to track a wide range of events that occur when users interact with your Flash apps. We are constantly growing the range of functions available in order to capture that data more richly.

Tracking methods supported by the AS3 Tracker at a glance:

| **Function**                                                | **Description*                                         |
|------------------------------------------------------------:|:-------------------------------------------------------|
| [`trackScreenView()`](#screen-view)                         | Track the user viewing a screen within the application |
| [`trackEcommerceTransaction()`](#ecommerce-transaction)     | Track an ecommerce transaction and its items           |
| [`trackStructuredEvent()`](#struct-event)                   | Track a Snowplow custom structured event               |
| [`trackUnstructuredEvent()`](#unstruct-event)               | Track a Snowplow custom unstructured event             |

[Back to top](#top)

<a name="common" />

### 4.1 Common

All events are tracked with specific methods on the tracker instance, of the form `trackXXX()`, where `XXX` is the name of the event to track.

[Back to top](#top)

[Back to top](#top)

[screenResolutionX]: http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/system/Capabilities.html#screenResolutionX
[screenResolutionY]: http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/system/Capabilities.html#screenResolutionY
[externalInterface]: http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/external/ExternalInterface.html
[base64]: https://en.wikipedia.org/wiki/Base64
