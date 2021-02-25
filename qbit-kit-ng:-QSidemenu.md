# QSidemenu

Module that renders a sidenav menu, based on some config, and exposes a service that can manage the sidemenu.


## Usage

### Importing:
```ts
import { QSidemenuModule } from '@qbitartifacts/qbit-kit-ng';
```

### Add the module 
`app.module.ts`
```ts
{
  imports: [QSidemenuModule]
}
```

### Add the component
`app.component.html`
```html
<qbit-sidemenu></qbit-sidemenu>
```

### Define the items
Now create the list of items that the menu should render, there are various types of items, see [examples](#items-examples)

```ts
export const SIDEMENU_ITEMS: QSidemenuItem[] = [
  {
    name: 'dashboard',
    icon: 'dashboard',
    label: 'DASHBOARD',
    route: '/dashboard',
    permission: PermissionUser,
  },
]
```

### Provide items, so sidemenu can find them

`app.module.ts`
```ts
providers: [
    {
      provide: QBIT_SIDEMENU_ITEMS,
      useValue: SIDEMENU_ITEMS,
    },
]
```

### Using the service
#### Toggling menu
With the service we can open/close and toggle sidemenu:
```ts
constructor(public sidemenu: QSidemenuService) {
    this.sidemenu.open();
    this.sidemenu.closed();
    this.sidemenu.toggle();
}
```


### Items Examples
#### Interface

```ts
export interface QSidemenuItem {
  name: string;
  icon?: string;
  label: string;
  route?: string;
  separator?: boolean;
  action?: (...args: any[]) => any;
  permission?: InternalPermission;
  isExternal?: boolean;
  keyValue?: boolean;
  value?: any;
  badge?: string;
}
```


#### Item with Route
```ts
{
    name: 'dashboard',
    icon: 'dashboard',
    label: 'DASHBOARD',
    route: '/dashboard',
    permission: PermissionUser,
}
```

#### Separator
```ts
{
    name: 'admin_separator',
    separator: true,
    label: 'ADMIN',
    permission: PermissionAdmin,
}
```

#### Custom Key-Value
```ts
{
    name: 'panel_version',
    keyValue: true,
    label: 'PANEL',
    value: environment.version,
    permission: PermissionUser,
}
```
