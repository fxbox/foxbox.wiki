This is a script detailing step-by-step how to run and prepare the G1 demos.

As for all demos, assume that the person who was supposed to run the demo is stuck in the airplane and someone else has to do it instead, someone who has never used Foxbox and who is operating with 12 hours of jetlag, stress and an unreliable network. Oh, and it's raining, too.

# Initial setup

## Setting up the Foxbox
### Cloning and building

- TBD: What branch? (Once we are satisfied that the demos work, we'll want to freeze a branch).
- TBD: What `features`?
- TBD: Any environment variables?

TBD: @aosmond, @ferjm, @sgiles

### Cleaning up stale recipes and certs

```sh
# From the foxbox/ directory
$ rm ~/.local/share/foxbox/thinkerbell_scripts.sqlite
$ \rm -Rf certs/
```

### Launching

TBD: Full command-line, including command-line options and environment variables.

TBD: Who should I contact if I can't launch it?

TBD: @aosmond, @ferjm

### Creating account and capturing token

TBD: Do we need to capture the token for WebPush to work? If we have test confirmation (with @gmarty/@francisco) that this is not necessary, probably remove this section.

TBD: @aosmond, @ferjm



# Demo 1

> When John is away from home, Foxbox alerts him of an intruder barging in through the patio door (Notification says: “Your bedroom patio door has just been opened. Here is a photo of what I see".)

## Setting up the Devices
### Motion Sensor or Window Opened Detector
TBD: @julienw

- TBD: How do I pair the device?
- TBD: How do I check that it has been detected?
- TBD: How long does it take?
- TBD: Who can help me if it doesn't work?

### IP Camera
TBD: @dhylands, @jlorenzo

- TBD: How do I pair the device?
- TBD: How do I check that it has been detected?
- TBD: How long does it take?
- TBD: Who can help me if it doesn't work?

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

# Demo 2

> When Alex leaves home in a hurry, Foxbox takes care of locking front door and turning off kitchen lights and notifies Alex of the same. Notification says: "Hello Alex, I've turned your kitchen lights off & locked the door for you. Have a wonderful day"!

## Setting up the Devices
### Motion Sensor / Door Closed
TBD: @julienw

- TBD: How do I pair the device?
- TBD: How do I check that it has been detected?
- TBD: How long does it take?
- TBD: Who can help me if it doesn't work?

### Lights
TBD: @cr, @jlorenzo

- TBD: How do I pair the device?
- TBD: How do I check that it has been detected?
- TBD: How long does it take?
- TBD: Who can help me if it doesn't work?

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
