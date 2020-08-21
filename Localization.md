Services has made a effort to locate all messages, from syntax errors to status messages, into a single proterties file. Services ships several variants of these file, each file for one locale.

## Translations
Currently there are only two available translations that get shiped with Services. These are:

* _**English** (identifier: **`en`**)_ 
* _**German** (identifier: **`de`**)_

To change between these translations use the `locale` option in the [Services Configuration](https://github.com/G4meMas0n/Services/wiki/Configuration#plugin-configuration-file-top), in which you must specify the identifier of the desired language, such as _`en`_ or _`de`_.

### Defining Locales
Even when there are currently only two available translations, you can also define new locales. For defining new translations you can download one of the latest available `messages_<identifier>.properties` translations from [here](https://github.com/G4meMas0n/Services/tree/release/Services/src/main/resources/resources) and place it into a `resources` folder in your Services directory. Now you can rename the identifier of the downloaded file to the identifier of the locale you want to define.

_Please make sure to update the `locale` option in the Services Configuration to the identifier of your defined locale to use your translation._

<!--
_If you want to submit your defined locale to improve the translations of Chats, you can submit your locales [here](https://github.com/G4meMas0n/Services/issues)._
-->
<br/>

## Customizing
It is also possible to use these translation files to define your own custom messages. This gives you the ability to customize messages and/or to color scheme messages, for a more customized feel. You can find the lastest translation files [here](https://github.com/G4meMas0n/Services/tree/release/Services/src/main/resources/resources), to place it into a `resources` folder in your Services directory.

_**Note:** To deal with things such as parameter changes, or syntax changes of messages, you will generally need to periodically update your translation files. This is best done with a tool that hightlights changes between two text files._

### Minor Changes
If you want to edit only one or two messages instead of the entire translation you can do this by deleting all messages from your custom translation file that you don't want to edit, leaving only these messages you want to change.

### Colorize Messages
If you want to colorize messages you can do this by adding the [Minecraft Color Code](https://minecraft.gamepedia.com/Formatting_codes#Color_codes) of the wanted color to the message. This should then look like this if you want to colorize the message in yellow for example:

```
example=§eExample Message.
```

instead of:

```
example=Example Message.
```

### Disabling Messages
It is also possible to disable or hide most of the messages, by leaving the message you want to disable blank. This should then look like this:

```
example=
```

instead of:

```
example=Example Message.
```