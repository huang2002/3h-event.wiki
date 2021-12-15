# EventEmitter

```ts
/**
 * Select the event with specific name.
 */
type SelectEvent<Events, Name extends EventName> = Extract<Events, Event<Name, any>>;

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
class EventEmitter<EventType extends Event = Event> {

    /**
     * eventName -> listenerRecords[]
     */
    readonly listenerMap: Map<EventType['name'], ListenerRecord<EventType>[]>;

    /**
     * Returns `true` if some listeners are triggered;
     * Returns `false` if there are no listeners.
     */
    emit(event: EventType): boolean;

    /**
     * Add a listener that listens on specific event.
     */
    addListener<K extends EventType['name']>(eventName: K, listener: EventListener<SelectEvent<EventType, K>>, once?: boolean): this;

    /**
     * Shortcut for `addListener`. (bound)
     */
    on: <K extends EventType["name"]>(eventName: K, listener: EventListener<Extract<EventType, Event<K, any>>>, once?: boolean) => this;

    /**
     * addListener(eventName, listener, true)
     */
    once<K extends EventType['name']>(eventName: K, listener: EventListener<SelectEvent<EventType, K>>): this;

    /**
     * Remove a listener by passing the same arguments
     * that you passed to `addListener`.
     */
    removeListener<K extends EventType['name']>(eventName: K, listener: EventListener<SelectEvent<EventType, K>>, once?: boolean): this;

    /**
     * Shortcut for `removeListener`. (bound)
     */
    off: <K extends EventType["name"]>(eventName: K, listener: EventListener<Extract<EventType, Event<K, any>>>, once?: boolean) => this;
}
```
