Roundcube uses [ember-i18n](https://github.com/jamesarosen/ember-i18n) for internationalization.

# How it works

Shell will detect the browser's locale code by reading `navigator.language`. It is expected that translations are not always complete - the only locale guaranteed to have a defined string for every label is `en`, which is what Roundcube is developed in. Suppose the detected locale code is `de-AT`; then Shell uses, in order of decreasing priority:

1. `de-AT` (region-specific translation)
2. `de` (language translation) 
3. `en` (default english string)

Thus, if an American English (`en-US`) translation is desired, it is only necessary to define overrides like `color` for `colour`, etc.

# Translate

Suppose you're writing an app called `Tasks`. Inside the Ember addon, create a structure like this:

```
app/
  locales/
    tasks/
      en/
        translations.js
      de/
        translations.js
      ...
```

Only the `en` directory is _required_. The translations.js file looks like:

```js
export default {
  appName: 'Aufgaben',
  task: {
    new: 'Neu',
    edit: 'Edieren',
    delete: 'Löschen'
  }
}
```

# Develop

Shell automatically picks up translations from all available apps, so you don't need to do anything there.
Use the `ember-i18n` helpers to refer to the labels. The labels for the Tasks app are available under the `tasks` key.

1. For a text node, try `{{t 'tasks.task.delete'}}`.
2. Inside an attribute, try `<input placeholder=(t 'tasks.task.new')>`.
3. Within js, try `var deleteString = this.get('i18n').t('tasks.task.delete');`