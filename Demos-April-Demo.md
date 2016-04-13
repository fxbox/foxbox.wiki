## Setting up the Foxbox

### Cloning the code.
At the point this guide was written the HEAD revision was /*(ferjm)TODO: get latest rev with webpush mac support*/

### Building

Install these [dependencies](https://github.com/fxbox/foxbox#build-requirements) and run

`cargo build`

### Running the box
Simply running

`cargo run`

should make the work.

This now defaults to use our dev server at `knilxof.org`.

**Note**: This will run with TLS support. There are currently some [issues](https://github.com/fxbox/foxbox/issues/358) with this on Linux.

If you see this panic:

`thread 'Registrar' panicked at 'called `Result::unwrap()` on an `Err` value: Error { repr: Os { code: 2, message: "No such file or directory" } }', ../src/libcore/result.rs:746`

and you are on Mac, try removing the `certs` folder and running `cargo run` again.

If you don't need to test WebPush (unlikely for the demo, but you may want to for other tests) you can try running the box without TLS support like this:

`cargo run --disable-tls`

# Demo 1

**Description** Pilot Scene: When John is away from home, Foxbox alerts him of an intruder barging in through the patio door (Notification says: “Your bedroom patio door has just been opened. Here is a photo of what I see".)

### Creating account and capturing token
TBD: @aosmond, @ferjm

## Setting up the Devices
### Motion Sensor or Window Opened Detector
TBD: @julienw

### IP Camera
TBD: @dhylands, @jlorenzo

## Setting up the Front-end
TBD: @aosmond, @ferjm

## Pushing the Recipe (skip this step if the Front-end can handle Recipes)
TBD: @yoric

# Demo 2

**Description** When Alex leaves home in a hurry, Foxbox takes care of locking front door and turning off kitchen lights and notifies Alex of the same. Notification says: "Hello Alex, I've turned your kitchen lights off & locked the door for you. Have a wonderful day"!

## Setting up the Devices
TBD: @julienw

## Setting up the Front-end
TBD: @aosmond, @ferjm

## Pushing the Recipe (skip this step if the Front-end can handle Recipes)
TBD: @yoric
