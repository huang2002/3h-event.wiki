# Event

```ts
/**
 * Type of event names.
 */
type EventName = string | symbol;

/**
 * Type of event description.
 */
interface EventDescription<NameType extends EventName, DataType> {
    /**
     * Event name.
     */
    name: NameType;
    /**
     * Event data.
     */
    data: DataType;
    /**
     * Whether the propagation of the event
     * can be stopped by invoking `event.stop`.
     * @default false
     */
    stoppable?: boolean;
    /**
     * Whether the default behaviour of the event
     * can be canceled by invoking `event.cancel`.
     * @default false
     */
    cancelable?: boolean;
    /**
     * The time stamp when the event is created.
     * @default Event.getTimeStamp()
     */
    timeStamp?: number;
}

/**
 * Type of event initializers
 * that return event description dynamically.
 */
type EventInitializer<NameType extends EventName, DataType> = (timeStamp: number) => EventDescription<NameType, DataType>;

/**
 * Type of event init arg.
 */
type EventInit<NameType extends EventName, DataType> = EventDescription<NameType, DataType> | EventInitializer<NameType, DataType>;

/**
 * Class of event objects.
 */
class Event<NameType extends EventName = EventName, DataType = unknown> {

    /**
     * The time stamp generator.
     * @default Date.now
     */
    static getTimeStamp: () => number;

    /**
     * The constructor of event objects.
     */
    constructor(init: EventInit<NameType, DataType>);

    /**
     * The name of the event.
     */
    readonly name: NameType;

    /**
     * The time stamp when the event is created.
     * @default Event.getTimeStamp()
     */
    readonly timeStamp: number;

    /**
     * Custom event data.
     */
    readonly data: DataType;

    /**
     * Wether the propagation of the event
     * can be stopped by invoking `event.stop`.
     * @default false
     */
    readonly stoppable: boolean;

    /**
     * Whether the default behaviour of the event
     * can be canceled by invoking `event.cancel`.
     * @default false
     */
    readonly cancelable: boolean;

    /**
     * Whether the propagation of the event
     * has been stopped.
     */
    get stopped(): boolean;

    /**
     * Whether the default behaviour should be canceled.
     */
    get canceled(): boolean;

    /**
     * Stop the propagation of the event.
     */
    stop(): void;

    /**
     * Cancel the default behaviour the event.
     */
    cancel(): void;
}
```
