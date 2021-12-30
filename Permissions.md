### Permission Shortcuts:
* [General Permission](https://github.com/G4meMas0n/Plugins/wiki/Permissions#general-permissions-top)
* [Service Permission](https://github.com/G4meMas0n/Plugins/wiki/Permissions#service-permissions-top)
<br/>

## General Permissions [(TOP)](https://github.com/G4meMas0n/Services/wiki/Permissions)

```
services.manage
```

* **Description:** Allows to access the main `/services` command.

```
services.manage.reload
```

* **Description:** Allows to access the `/services reload` command.

```
services.manage.version
```

* **Description:** Allows to access the `/services version` command

```
services.manage.*
```

* **Description:** Allows to access all managing commands of this plugin.
* **Childrens:** `services.manage`, `services.manage.reload`, `services.manage.version`
<br/>

## Service Permissions [(TOP)](https://github.com/G4meMas0n/Services/wiki/Permissions)

```
services.service
```

* **Description:** Allows to access and use services.
* **Note:** Players with this permission can use service mode when they holds a specified service item.

***

```
services.bypass.grace
```

* **Description:** Allows to bypass the service grace timer.

```
services.bypass.restriction
```

* **Description:** Allows to bypass the service damage restrictions.

```
services.bypass.warmup
```

* **Description:** Allows to bypass the service warmup timer.

```
services.bypass.*
```

* **Description:** Allows to bypass all the service restrictions and timers.
* **Children:** `services.bypass.grace`, `services.bypass.restriction`, `services.bypass.warmup`

***

```
services.environment.nether
```

* **Description:** Allows to use services in the `NETHER` environment.
* **Note:** This permission is only functional when the [permission-per-environment](https://github.com/G4meMas0n/Services/wiki/Configuration) option is enabled.
<br/>

```
services.environment.normal
```

* **Description:** Allows to use services in the `NORMAL` environment.
* **Note:** This permission is only functional when the [permission-per-environment](https://github.com/G4meMas0n/Services/wiki/Configuration) option is enabled.
<br/>

```
services.environment.the_end
```

* **Description:** Allows to use services in the `THE_END` environment.
* **Note:** This permission is only functional when the [permission-per-environment](https://github.com/G4meMas0n/Services/wiki/Configuration) option is enabled.
<br/>

```
services.environment.*
```

* **Description:** Allows to use services in all specified service environments.
* **Note:** This permission is only functional when the [permission-per-environment](https://github.com/G4meMas0n/Services/wiki/Configuration) option is enabled.

***

```
services.item.<item-key>
```

* **Description:** Allows to use the specified item as service item.
* **Note:** This permission is only functional when the [permission-per-item](https://github.com/G4meMas0n/Services/wiki/Configuration) option is enabled.
* **Replacements:**
  * `<item-key>`: Should be replaced with the item-key of a Material that is a specified service item.
<br/>

```
services.item.*
```

* **Description:** Allows to use all specified service items.
* **Note:** This permission is only functional when the [permission-per-item](https://github.com/G4meMas0n/Services/wiki/Configuration) option is enabled.

***

```
services.world.<world>
```

* **Description:** Allows to use services in the specified world.
* **Note:** This permission is only functional when the [permission-per-world](https://github.com/G4meMas0n/Services/wiki/Configuration) option is enabled.
* **Replacements:**
  * `<world>`: Should be replaced with the name of a specified service world.
<br/>

```
services.world.*
```

* **Description:** Allows to use services in all specified service worlds.
* **Note:** This permission is only functional when the [permission-per-world](https://github.com/G4meMas0n/Services/wiki/Configuration) option is enabled.