# Creating your own plugin
## General
In the below table, the sample is based on a plug-in being a tool `Slack` implementing the service `Talk`.
All Java classes are in the directory `org/ligoj/app/plugin/${service}/${tool}`, aliased as `$base_java`. So all java packages of this plug-in starts with `org.ligoj.app.plugin.${service}.${tool}`. For our sample, it is: `org.ligoj.app.plugin.talk.slack`. Sub-packages are also allowed.

All Web resources are in the directory `META-INF/resources/webjars/service/${service}/${tool}`, aliased as `${base_web}`. For our sample, it is: `META-INF/resources/webjars/service/talk/slack`.

All entities to be installed on setup are in the directory `csv`.

|Pattern file|Sample|Role|
|--|--|--|
|${base_java}/${Tool}Resource.class|SlackResource.class|Plugin definition|
|${base_web}/img/${tool}.png|img/slack.png|16x icon|
|${base_web}/img/${tool}x64.png|img/slack.png|64x icon|
|${base_web}/img/${tool}x64w.png|img/slack.png|64x white icon|
|${base_web}/nls/messages.js|nls/messages.js|English i18n messages|
|${base_web}/nls/${lang}/messages.js|nls/fr/messages.js|Specific i18n messages|
|${base_web}/${tool}.css|slack.css|CSS|
|${base_web}/${tool}.js|slack.js|JS code|
|${base_web}/${tool}.html|slack.html|HTML template|
|csv/node.csv||[Node](https://github.com/ligoj/ligoj-api/blob/master/plugin-core/src/main/java/org/ligoj/app/model/Node.java) entities to persist|
|csv/parameter.csv||[Parameter](https://github.com/ligoj/ligoj-api/blob/master/plugin-core/src/main/java/org/ligoj/app/model/Parameter.java) entities to persist|
|csv/parameter-value.csv||[ParameterValue](https://github.com/ligoj/ligoj-api/blob/master/plugin-core/src/main/java/org/ligoj/app/model/ParameterValue.java) entities to persist (optionnal)|
