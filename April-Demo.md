This is a script detailing step-by-step how to run and prepare the G1 demos.

As for all demos, assume that the person who was supposed to run the demo is stuck in the airplane and someone else has to do it instead, someone who has never used Foxbox and who is operating with 12 hours of jetlag, stress and an unreliable network. Oh, and it's raining, too.

# 1. Initial setup

## 1.1 Setting up the Foxbox

- Clone the code

```ssh
git clone git@github.com:fxbox/foxbox.git
cd foxbox
```

FIXME(@Yoric): We'll branch out sooner or later, so this instruction will be updated.


- Install the [dependencies](https://github.com/fxbox/foxbox#build-requirements).
- Cleanup

```sh
# From the foxbox/ directory
$ rm ~/.local/share/foxbox/
$ \rm -Rf certs/
```

- Build

```ssh
cargo build
```

- Run
```ssh
cargo run
```

This now defaults to use our dev server at `knilxof.org` and runs with TLS support.

FIXME(@ferjm): Add tunneling options

### Variant: Running the box without TLS and WebPush

Until TLS works/if you don't need to test WebPush (unlikely for the demo, but you may want to for other tests) you can try running the box without TLS support like this:

```ssh
cargo run --disable-tls
```

### Known issues running the box

* You will find issues running the box if you have not clean your `certs` folder after LetsEncrypt support [landed](https://github.com/fxbox/foxbox/pull/281).
* TLS is currently broken. Check this [issue](https://github.com/fxbox/foxbox/issues/358) to follow its progress.
* Try removing the `certs` folder and running `cargo run` again if you see this panic on Mac:

```ssh
thread 'Registrar' panicked at 'called `Result::unwrap()` on an `Err` value: Error { repr: Os { code: 2, message: "No such file or directory" } }', ../src/libcore/result.rs:746
```

### Cleaning up
If you want to start over.
```sh
# From the foxbox/ directory
$ rm ~/.local/share/foxbox/
$ \rm -Rf certs/
```
This cleans the profile folder (containing the users, config and recipes databases).

### Getting help
@ferjm, @sgiles, @michielbdejong on #foxlink IRC channel

## 1.2 Obtaining the box's URLs

**If you are going to test everything from the demo app, you don't need to worry about this cause the app handles all of this under the hood, so you can safely skip this section.**

To obtain the URLs that you can use to access your box through the [current REST API](https://wiki.mozilla.org/Connected_Devices/Projects/Project_Link/Taxonomy#Current_REST_API), you'll need to browse to `https://knilxof.org:4443/ping`. There you should find a JSON object like:

```json
[
  {
    "public_ip": "88.1.xxx.xxx",
    "client": "87dc95606d7fd1186bbee2523fxxx",
    "message": "{\"local_origin\":\"https:\/\/local.87dc95606d7fd1186bbee2523fxxx.box.knilxof.org:3000\",\"tunnel_origin\":\"https:\/\/remote.87dc95606d7fd1186bbee2523fxxx.box.knilxof.org\"}",
    "timestamp": 1460623189
  }
]
```

* `local_origin` is the URL that you should use to access your box from the same network your box is running. **Note**: if you disabled TLS support, you might also be able to access it through `localhost:3000`.
* `tunnel_origin` is the URL that you should use to access your box from outside of the network where your box is running. **Note**: you won't see this URL if you didn't enabled tunneling support (`-t` and `-s` options). 

### Getting help
@ferjm, @sgiles, @michielbdejong on #foxlink IRC channel

## 1.3 Setting up authentication

### With the demo app
* Go to https://fxbox.github.io/app
* You should see [this screen](http://i.imgur.com/Q13OzZm.png).
* Click on the 'Log in' button. This will redirect you to the box.
* If you have not previously created an admin account, [you will be asked](http://i.imgur.com/AdCuLKy.png) to enter a password twice. **Note:** account creation only works when you run the app inside the same network the box is running.
* If you already have setup the box's admin account, [you will be asked](http://i.imgur.com/cy8ekVl.png) to enter the admin password.
* After entering the password(s) you should see [this screen](http://i.imgur.com/xiqDFx2.png).
* The app stores the session and you shouldn't worry about manually authenticating any request. All happens under the hood.


### Without the demo app (REST API)

Requests to endpoints that require user authentication (basically all except `/users/setup`, `/users/login` and `/ping`) must contain a header including a signed [JWT](https://jwt.io/).

To obtain a signed JWT you need to make use of the users [REST API](https://github.com/fxbox/users/blob/master/doc/API.md REST API):

* If you do not have an admin user registered in the box, you'll need to create one. To do that you need to send a POST request to the `/users/setup` endpoint with a body including the user name, user email and user password.
**Note:** account creation only works when you run the app inside the same network the box is running.
```ssh
   POST /users/setup HTTP/1.1
   Content-Type: application/json
   {
     "email": "user@domain.org",
     "username": "Pepe",
     "password": "whatever"
   }
```

* If you already have a user, you can request a new session token sending a POST request to the `/users/login` endpoint including a basic authorization header with *username:password* encoded in Base64. You can use this [online tool](https://www.base64encode.org/) to get the encoded *username:password* value.
**Note**: If you setup the box from the app you'll need to use the user name *admin*

```ssh
   POST /users/login HTTP/1.1
   Content-Type: application/json
   Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
```

In both cases successful responses will contain the session token.
```ssh
   HTTP/1.1 201 OK
   Connection: close
   {
     "session_token":  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjEiLCJuYW1lIjoidXNlcm5hbWUifQ.IEMuCIdMp53kiUUoBhrxv1GAPQn2L5cqhxNmCc9f_gc"
   }
```
This token is the one that you need to use to make requests to the boxes' endpoints that requires authentication. Use the JWT with this header:
```json
   {
    "Authorization": "Bearer <jwt>"
   }
```
For example:
```ssh
   POST /api/v1/services HTTP/1.1
   Content-Type: application/json
   Authorization: Bearer eyJ0eXAiOiJKV1QiLCJraWQiOm51bGwsImFsZyI6IkhTMjU2In0.eyJpZCI6MiwibmFtZSI6ImFkbWluIn0.JNtvokupDl2hdqB+vER15y89qigPc4FviZfJOSR1Vso
```

### Cleaning stuff
If you find issues creating the admin user or login in the box, you can try starting from scratch by:
*  Removing the users DB located at ~/.local/share/foxbox/users.sqlite
* If you are using the app, cleaning the session by running `foxbox.clear()` from the [web console](https://developer.mozilla.org/en/docs/Tools/Web_Console)

### Getting help
@ferjm on #foxlink IRC channel

## 1.4 Preparing to receive WebPush notifications

**The demo app is not ready yet to subscribe to push notifications so you'll need to use the current REST API. Check https://github.com/fxbox/app/pull/25 to follow the progress on the demo app support**

### Get a push subscription

* Browse to https://mozilla-services.github.io/WebPushDataTestPage/ from Firefox.
* Click on `Register the Service Worker...`
* Allow the permission to receive notifications from this page.
* Click on `Get subscription info`
* Copy the `endpoint` and `p256dh Key` values.
* You can close the test page if you want, but do not close the browser. Otherwise, you won't get any notification (at least not on Firefox).

### Register a push subscription into your box

```ssh
PUT /api/v1/channels/set HTTP/1.1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJraWQiOm51bGwsImFsZyI6IkhTMjU2In0.eyJpZCI6MSwibmFtZSI6ImFkbWluIn0.+WzWSLWlP/oPoIMdcRtjNpESh2jk1oQIuaBSG8mxmWs

{"select": {"id": "setter:subscribe.webpush@link.mozilla.org"}, "value": {"Json": {"subscriptions":[{"push_uri":"https://updates.push.services.mozilla.com/push/v1/gAAAAABXDpIsS-SyN3cuMTcGjUnizYkahEmsHvEWYlfFFEuSoHQWEYEvgTSyXf7jguYpvEZiclBK4CzgUv9CPbZoIJ8O4dVXnP1jFQC0Y7UoMqaT0Aut68nLbTI2w09kYsgiabe3qQIL","public_key":"BFzTzpsvbLyHmUdqSKV7NDJlsOaE8L9R7eTBf9f43XN4-EcP5BTL0SBYsHC3hsA9XarWgYP46TpLcACht-uz778"}]}}}
```

where `push_uri` is the value of `endpoint` and `public_key` is the value of `p256dh Key`, both copied in the previous step.

You should get a response like

```ssh
HTTP/1.1 200 OK
Date: Thu, 14 Apr 2016 11:32:47 GMT
Access-Control-Allow-Headers: accept, authorization, content-type
Content-Type: application/json; charset=utf-8
Access-Control-Allow-Methods: GET, POST, PUT
Content-Length: 50
Access-Control-Allow-Origin: *

{"setter:subscribe.webpush@link.mozilla.org":null}
```

### Set a resource to receive push notifications on

```ssh
PUT /api/v1/channels/set HTTP/1.1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJraWQiOm51bGwsImFsZyI6IkhTMjU2In0.eyJpZCI6MSwibmFtZSI6ImFkbWluIn0.+WzWSLWlP/oPoIMdcRtjNpESh2jk1oQIuaBSG8mxmWs

{"select": {"id": "setter:resource.webpush@link.mozilla.org"}, "value": {"Json": {"resources":["res1"]}}}
```

You should get a response like

```ssh
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: accept, authorization, content-type
Content-Type: application/json; charset=utf-8
Content-Length: 49
Access-Control-Allow-Methods: GET, POST, PUT
Date: Thu, 14 Apr 2016 11:37:25 GMT

{"setter:resource.webpush@link.mozilla.org":null}
```

### Send a push notification to that resource

```ssh
PUT /api/v1/channels/set HTTP/1.1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJraWQiOm51bGwsImFsZyI6IkhTMjU2In0.eyJpZCI6MSwibmFtZSI6ImFkbWluIn0.+WzWSLWlP/oPoIMdcRtjNpESh2jk1oQIuaBSG8mxmWs

{"select": {"id": "setter:notify.webpush@link.mozilla.org"}, "value": {"Json": {"resource":"res1","message":"push_message_data"}}}
```

You should get a response like

```ssh
HTTP/1.1 200 OK
Date: Thu, 14 Apr 2016 11:42:14 GMT
Access-Control-Allow-Headers: accept, authorization, content-type
Content-Type: application/json; charset=utf-8
Access-Control-Allow-Methods: GET, POST, PUT
Content-Length: 47
Access-Control-Allow-Origin: *

{"setter:notify.webpush@link.mozilla.org":null}
```

And if everything works fine, you should receive a notification in your browser.

### Getting help
@aosmond, @francisco, @ferjm on #foxlink IRC channel

# 2. Setting up for Demo 1

> When John is away from home, Foxbox alerts him of an intruder barging in through the patio door (Notification says: “Your bedroom patio door has just been opened. Here is a photo of what I see".)

## Setting up the Devices
### Motion Sensor or Door/Window Detector
Note: the Fibaro Motion Sensor does not need to be paired in secure mode but the Door/Window Detector needs it.

* If this is due to be executed somewhere else than where it has been built, look at https://github.com/fxbox/openzwave-adapter/wiki#configuration-paths-and-deployment first. Especially if you don't run with `cargo run`.
* How do I set up the zwave stick? Follow the information in https://github.com/fxbox/openzwave-adapter/wiki#access-a-controller.
* How do I pair the device? Follow the information in https://github.com/fxbox/openzwave-adapter/wiki#pairing-devices-with-controllers
* How do I check that it has been detected? Check [http://localhost:3000/api/v1/services](http://localhost:3000/api/v1/services). If you don't see your Getters, please follow the information in https://github.com/fxbox/openzwave-adapter/wiki#troobleshooting-getting-values. If you don't see your Services please follow the information in https://github.com/fxbox/openzwave-adapter/wiki#access-a-controller.
- How long does it take? between 15 and 30 minutes.
- Who can help me if it doesn't work? JulienW

### IP Camera
#### Pairing

No specific pairing is required.

Fabrice's camera (the one used during the workweek) already has the security disabled for snapshots.

### How do I check that the camera has been detected?
You should see an INFO line in the foxbox console output which looks something like this:
```
[2016-04-13 13:07:51.915] (10670) INFO  Adding IpCamera ae67e622-7a66-465e-bab0-28107b26d795 Manufacturer: D-Link Model: DCS-5010L Name: DCS-5010L(192.168.0.134:80)
```

You could also browse to http://localhost:3000/api/v1/services and look for a service with an adapter that starts with ip-camera.

If you run foxbox with --disable-tls, you can also run svc.py from tools/scripts:
```
> ./svc.py --service=ip-camera
Adapter: ip-camera@link.mozilla.org ID: service:ae67e622-7a66-465e-bab0-28107b26d795@link.mozilla.org
  setters:
    setter:password.ae67e622-7a66-465e-bab0-28107b26d795@link.mozilla.org
    setter:snapshot.ae67e622-7a66-465e-bab0-28107b26d795@link.mozilla.org
    setter:username.ae67e622-7a66-465e-bab0-28107b26d795@link.mozilla.org
  getters:
    getter:image_list.ae67e622-7a66-465e-bab0-28107b26d795@link.mozilla.org
    getter:image_newest.ae67e622-7a66-465e-bab0-28107b26d795@link.mozilla.org
    getter:password.ae67e622-7a66-465e-bab0-28107b26d795@link.mozilla.org
    getter:username.ae67e622-7a66-465e-bab0-28107b26d795@link.mozilla.org
```

### How long does it take?

On my home network, I have 4 cameras (all connected via Wifi) and they all show
up within a second or so of starting foxbox. The cameras use UPnP and the
D-Link cameras broadcasts itself once every 3 minutes. So if the UPnP broadcast
when foxbox starts is missed, then it should see one from the camera sometime
in the next 3-minutes.

### Configuration

Once you know the IP address of the camera (which you can determine by using the
log, or by using an Android network scanner like Fing, then you'll want to
configure the camera.

Browse to the camera's IP address. You'll need to login to the camera. The
factory shipped username is 'admin' and the password is blank.

#### Update the firmware

All of the cameras that I purchased came with really old firmware on them.
At least with the Android "mydlink lite" app, I found that they worked much
better after upgrading the firmware.

* Download the latest firmware for your camera. For example, for the DCS-5010L,
this page: http://support.dlink.ca/ProductInfo.aspx?m=DCS-5010L (click on Downloads)
had 1.13.05 available when this wiki was written. For different models, enter
the model number in the search at the top.
* Brose to the camera
* Click on the Maintenance tab (across the top) and then click on "Firmware Upgrade"
* Follow the directions.

#### Change the password (if desired - not required if you disable authentication in the next step).

* Browse to the camera
* Click on the Maintenance Tab
* Click on Admin on the left hand side
* Enter the old and new passwords and click Apply

The current camera adapter has getters/setters so that you can tell the camera
adapter what the username and password is, but I don't think that there is any
UI for this.

You can query what foxbox thinks the camera passwords are using:
```
./svc.py --get getter:password
```
and you can set the password for a specific camera using:
```
./svc.py --set setter:password.ae67e622-7a66-465e-bab0-b0c55421db02@link.mozilla.org=PASSWORD
```
replace setter:password.ae67e622-7a66-465e-bab0-b0c55421db02@link.mozilla.org with the setter for your camera (each camera will have a unique setter), and replace PASSWORD with the password you want to use.

#### Change the permissions for screen shots

* Browse to the camera
* Click on the Maintenance Tab
* Click on Admin on the left hand side
* In the middle of the page, in the "Server Settings" section, change the
"Snapshot URL Authentication" from Enable to Disable.
* Click Apply

### Who can help me if it doesn't work?

Ask dhylands on #foxlink IRC channel

## Setting up the Front-end

- TBD: How do I check that everything is setup correctly?
- TBD: Do we need to be on the same network? -- @Yoric
- TBD: Do we need the application to be pre-opened? -- @Yoric

TBD: @aosmond, @ferjm, @gmarty, @francisco

## Pushing the Recipe from the command-line (skip this step if the Front-end can generate this Recipe)

This assumes that Foxbox is running.

```
curl -X PUT http://localhost:3000/api/v1/channels/set -d -d '{"select":{"kind":"AddThinkerbellRule"},"value":{"ThinkerbellRule":{"name":"When there is movement in my bedroom, inform the user.0.33434943932748296","source":"{\"name\":\"When there is movement in my bedroom, inform the user.0.33434943932748296\",\"rules\":[{\"conditions\":[{\"source\":[{\"kind\":\"OpenClosed\",\"tags\":[]}],\"kind\":\"OpenClosed\",\"range\":{\"Eq\":{\"OpenClosed\":\"Open\"}}}],\"execute\":[{\"destination\":[{\"tags\":[]}],\"kind\":\"TakeSnapshot\",\"value\":{\"Unit\":null}},{\"destination\":[{\"kind\":\"WebPushNotify\"}],\"kind\":\"WebPushNotify\",\"value\":{\"WebPushNotify\":{\"message\":\"Your bedroom patio door has just been opened. Here is a photo of what I see.\",\"resource\":\"<This is a placeholder, apparently, it's not really needed>\"}}}]}]}"}}}'
```

In case of success, this will result in the following response:

```
{"thinkerbell-rule-add": null}
```

Rules are persisted across restarts. If this works once, this should continue working until you delete the rule/the db.

TBD: @aosmond, @ferjm Add the token.

**In case of problem**

- `curl: (52) Empty reply from server` You have a network problem. Do you have a public IP?
- Syntax Error: Contact @Yoric

# 3. Setting up for Demo 2

> When Alex leaves home in a hurry, Foxbox takes care of locking front door and turning off kitchen lights and notifies Alex of the same. Notification says: "Hello Alex, I've turned your kitchen lights off & locked the door for you. Have a wonderful day"!

## Setting up the Devices
### Motion Sensor / Door Lock
Note: the Fibaro Motion Sensor does not need to be paired in secure mode but the Door/Window Detector needs it. The Lock very likely needs to be paired in secure mode.

Otherwise [follow the guide above](#motion-sensor-or-doorwindow-detector).

### Philips Hue lights

Setting up the Philips Hue system requires **between five and ten minutes**. You should have:

- The Philips Hue bridge (small white box with a huge round button on top)
- Power supply for the Hue bridge
- An Ethernet cable and a port to hook it up to
- One or more Philips Hue light bulbs
- A matching number of free E27 light sockets or appropriate adapters

#### Setting up the Hue lights

The Philips Hue bridge comes with a set of light bulbs which are pre-paired with their bridge. This requires no additional setup. Light bulbs must be screwed into regular **E27 light bulb sockets** and **supplied with power**.

#### Setting up the Hue bridge

The Hue bridge requires power via its power supply and an Ethernet connection to the local network. The Hue bridge and the Foxbox daemon must be **connected to the same network**. Internet connection for the Hue bridge is desirable (potentially faster discovery), but not mandatory for operation. Once the Hue bridge is connected and **fully booted up** (takes one to two minutes), two blue LEDs (if Internet connection unavailable) or three blue lights (Internet connection available) light up on its surface.

#### Pairing with the Foxbox Daemon

Once the Hue bridge is connected and fully booted, and the Hue lights are in place, (re-)start the Foxbox daemon and observe the log output. You should see two lines:

```
[2016-04-13 19:52:37.751] INFO  Starting Hue Hub Service for 001788fffe22f7f1
[2016-04-13 19:52:37.799] WARN  Philips Hue detected but not paired. Please, push pairing button on Philips Hue Bridge ID 001788fffe22f7f1 to start using it.
```

At this point, you must press the pairing button on the Hue bridge. It's the giant round button covering most of the bridge's top surface. You have two minutes to complete the pairing process before a timeout occurs. In that case, you need to restart the Foxbox daemon and try again. The timeout is announced on the console as:

```
[2016-04-13 19:54:37.851] WARN  Pairing timeout with Philips Hue Bridge ID 001788fffe22f7f1
```

Pairing is permanent until the config file in ```~/.local/share/foxbox/foxbox.conf``` is deleted. The daemon will **not need to be paired again after restart**. Successful pairing is announced on the console as follows:

```
[2016-04-13 19:55:32.122] INFO  Connected to Philips Hue bridge model BSB002, ID 001788FFFE22F7F1, software version 01031131, IP address 172.16.0.6
[2016-04-13 19:55:32.265] INFO  New Philips Hue Extended Color Light service for light 1 on bridge 001788fffe22f7f1
[2016-04-13 19:55:32.273] INFO  New Philips Hue Extended Color Light service for light 2 on bridge 001788fffe22f7f1
[2016-04-13 19:55:32.289] INFO  New Philips Hue Extended Color Light service for light 3 on bridge 001788fffe22f7f1
```

#### Testing the setup

To test the setup, you can temporarily run the Foxbox daemon **without authentication and TLS support**. First, change *Cargo.toml* from

```
[features]
default = ["authentication"]
```

to

```
[features]
default = []
```

and rebuild the Foxbox daemon. Then run it with ```cargo run -- --disable-tls``` and execute the script ```docs/scripts/huedemo.sh```. It will blink all the connected Hue lights a couple of times and then quit with all the lights turned off – which is probably easier on your eyes than the "full bright white" setting a freshly powered-on Hue light greets you with. Don't forget to **re-enable authentication, rebuild, and restart the daemon one last time** without the ```--disable-tls``` option.

#### Getting help

If things go wrong, contact Christiane Ruetten, **cr** on the **#foxlink** IRC channel. Her mobile number is in the Mozilla phone book.
 
**TBD** Who is present in the office that day and can help with setting up Hue bridges?


## Setting up the Front-end

- TBD: How do I check that everything is setup correctly?
- TBD: Do we need to be on the same network?
- TBD: Do we need the application to be pre-opened?
- TBD: Anything else?

TBD: @aosmond, @ferjm, @gmarty, @francisco

## Pushing the Recipe (skip this step if the Front-end can generate and push this Recipe)

```
curl -X PUT http://localhost:3000/api/v1/channels/set -d '{"select":{"kind":"AddThinkerbellRule"},"value":{"ThinkerbellRule":{"name":"When nobody is home, close the lock, turn off everything.","source":"{\"name\":\"When nobody is home, close the lock, turn off everything.\",\"rules\":[{\"conditions\":[{\"source\":[{\"kind\":\"OpenClosed\"}],\"kind\":\"OpenClosed\",\"range\":{\"Eq\":{\"OpenClosed\":\"Closed\"}},\"duration\":10}],\"execute\":[{\"destination\":[{\"tags\":[]}],\"kind\":\"LightOn\",\"value\":{\"OnOff\":\"Off\"}},{\"destination\":[{\"tags\":[]}],\"kind\":\"DoorLocked\",\"value\":{\"DoorLocked\":\"Locked\"}},{\"destination\":[{\"kind\":\"WebPushNotification\"}],\"kind\":\"WebPushNotification\",\"value\":\"Hello Alex, I have turned your kitchen lights off & locked the door for you. Have a wonderful day!\"}]}]}"}}}'
```

In case of success, this will result in the following response:

```
{"thinkerbell-rule-add": null}
```

Rules are persisted across restarts. If this works once, this should continue working until you delete the rule/the db.

TBD: @aosmond, @ferjm Add the token.

**In case of problem**

- `curl: (52) Empty reply from server` You have a network problem. Do you have a public IP?
- Syntax Error: Contact @Yoric
