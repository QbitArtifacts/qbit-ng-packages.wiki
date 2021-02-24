#### QEventsService

This service is used as a pub-sub internally, with some extra functionality.

**Usage:**

```ts
import { QEventsService } from '@qbitkit-ng/public-api';

class MyComponent {
  constructor(public events$: EventsService) {
    this.events.on('event-name').subscribe(action);

    // You can find a specific event as well
    this.events.find('event-name').subscribe(action);

    // Fire event
    this.events.fire('event-name', { data: 'goes here' });

    // Remove listener
    this.events.off('event-name');
  }
}
```
