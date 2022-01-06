# EventEmitter

```ts
/**
 * Type of event maps.
 */
interface EventMap {
    [eventName: string]: Event;
}

/**
 * Type of event listeners.
 */
type EventListener<EventType extends Event = Event> = (event: EventType) => void;

/**
 * Type of listener records.
 */
interface ListenerRecord<EventType extends Event> {
    listener: EventListener<EventType>;
    once: boolean;
}

/**
 * The class of event targets,
 * where `EventType` specifies what kind of events
 * the target can listen on or emit.
 * (You can use type unions to specify `EventType`.)
 */
class EventEmitter<Events extends EventMap = EventMap> {

    /**
     * eventName -> listenerRecords[]
     */
    readonly listenerMap: Map<keyof Events, ListenerRecord<Events[keyof Events]>[]>;

    /**
     * Returns `true` if some listeners are triggered;
     * Returns `false` if there are no listeners.
     */
    emit(event: Events[keyof Events]): boolean;

    /**
     * Add a listener that listens on specific event.
     */
    addListener<K extends keyof Events>(eventName: K, listener: EventListener<Events[K]>, once?: boolean): this;

    /**
     * Shortcut for `addListener`. (bound)
     */
    on: <K extends keyof Events>(eventName: K, listener: EventListener<Events[K]>, once?: boolean) => this;

    /**
     * addListener(eventName, listener, true)
     */
    once<K extends keyof Events>(eventName: K, listener: EventListener<Events[K]>): this;

    /**
     * Remove a listener by passing the same arguments
     * that you passed to `addListener`.
     */
    removeListener<K extends keyof Events>(eventName: K, listener: EventListener<Events[K]>, once?: boolean): this;

    /**
     * Shortcut for `removeListener`. (bound)
     */
    off: <K extends keyof Events>(eventName: K, listener: EventListener<Events[K]>, once?: boolean) => this;
}
```
