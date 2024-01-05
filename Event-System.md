#\# Events

Events identifiers are created using `createEvent<EventType>()`. This is a tag identifying the type of data passed to the event, and its unique id. These are used when calling calling events with emitters, or subscribing to them in listeners.

A listener can be any class. The methods in a listener that have the `@Subscribe` decorator will be called when the event passed in is emitted.

An `Emitter` is an object which will send events to listeners. When a listener is registered, any methods that have subscribed to an event will be added to the emitter and called when their respective events are emitted.

Here is an example of how this system would work.

```typescript
const NumberEvent = createEvent<number>();

class Listener {
  @Subscribe(NumberEvent)
  onEvent(data: number) {
    console.log(`Event called with data ${number}`);
  }
}

const emitter = new Emitter();
const listener = new Listener();
emitter.addListener(listener);
emitter.call(NumberEvent, 0); // Prints "Event called with data 0";
```