## QSnackBar

Service used to show a snack bar with a message.

### Import
```ts
import { QSnackBar } from '@qbitartifacts/qbit-kit-ng';

// app.module.ts
{
  providers: [QSnackBar]
}
``` 

### Usage
```ts
import { QSnackBar } from '@qbitartifacts/qbit-kit-ng';

class AppComponent {
  constructor(public snackbar$: QSnackBar) {}

  ngOnInit() {
    this.snackbar$.open(
      'New Crumb Title',
      'OK',
    ).subscribe(() => {

    });
  }
}
```

### API

```ts
class QSnackBar {
  public open(message: string, action: string = 'OK', options?: MatSnackBarConfig): MatSnackBarRef<SimpleSnackBar>;
}


```