# Introduction
Extension points are configurations defined in the plugin to contribute to the behavior of the application.
This extensions may:
- Change the UI
- Provide additional data collected by another plugins
- Add security levels

|Layer|Scope|Enablement|
|--|--|--|
|UI|Global|Create a file `META-INF/resource/webjars/bootstrap.private.js`. This JS code will be added to the initial JS code. For sample, it's possible to register an events, to add a menu entry,...|
