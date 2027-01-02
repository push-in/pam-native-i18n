# Changelog

## Unreleased

### Documentation

- The README no longer says that PAM Native's `Pam\Native\I18n\I18n` and
  `Pam\Native\Support\Format` are aliases of this plugin's classes: no released
  core has that extraction. It now says the plugin is a preview of it, what the
  core's classes do that the plugin does not yet (es and fr formatting, a
  `Format` that follows the active catalog's locale), that apps use the core
  until parity, and that installing the plugin makes the core's `I18n` resolve
  to the plugin's `Translator`. It also no longer says that the core's
  `useLocale()` has no `set()`: it has.
