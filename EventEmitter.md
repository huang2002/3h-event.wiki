# EventEmitter

```ts
type SelectEvent<Events, Name extends EventName> = Extract<Events, Event<Name, any>>;

type EventListener<EventType extends Event = Event> = (event: EventType) => void;

interface ListenerRecord<EventType extends Event> {
    listener: EventListener<EventType>;
    once: boolean;
}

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

    addListener<K extends EventType['name']>(eventName: K, listener: EventListener<SelectEvent<EventType, K>>, once?: boolean): this;

    /**
     * Shortcut for `addListener`. (bound)
     */
    on: <K extends EventType["name"]>(eventName: K, listener: EventListener<Extract<EventType, Event<K, any>>>, once?: boolean) => this;

    /**
     * addListener(eventName, listener, true)
     */
    once<K extends EventType['name']>(eventName: K, listener: EventListener<SelectEvent<EventType, K>>): this;

    removeListener<K extends EventType['name']>(eventName: K, listener: EventListener<SelectEvent<EventType, K>>, once?: boolean): this;

    /**
     * Shortcut for `removeListener`. (bound)
     */
    off: <K extends EventType["name"]>(eventName: K, listener: EventListener<Extract<EventType, Event<K, any>>>, once?: boolean) => this;
}
```
