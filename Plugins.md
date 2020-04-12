# What is a plugin ?
A single jar (archive) containing binaries (Java class files), configuration extensions and static resources.
A plugin can be:
- A service provider, for sample: [plugin-id](https://github.com/ligoj/plugin-id), [plugin-vm](https://github.com/ligoj/plugin-vm).
- A tool, implementing a service, for sample: [plugin-id-ldap](https://github.com/ligoj/plugin-id-ldap), [plugin-vm-aws](https://github.com/ligoj/plugin-aws)
- An embedded node instance or a more specific tool, for sample: [plugin-id-ldap-embedded](https://github.com/ligoj/plugin-id-ldap-embedded), [plugin-vm-azure-csp](https://github.com/ligoj/plugin-vm-azure-csp)
- A feature not based on a node, for sample: [plugin-iam-node](https://github.com/ligoj/plugin-iam-node)

# Dependency management
The process does not rely on OSGi like process, but is baseed on naming convention.

The plug-ins are added to the application class loader during the startup in the natural string order. This ensure that "plugin-service" is loaded before "plugin-service-tool"
All plug-ins are autowired and instantiated at the same time, but the initial data and exports follow the natural order.
"plugin-service-tool" plugin is implicitly depending on "plugin-service"

This implicity dependency can also be found in the `pom.xml` file. For now, the plugin manager does not use the Maven configuration to direct the loading order or the check during the deployment of a new plugin. So the administraive user must ensure, when the plug-in `plugin-service-tool` is installed, that the `plugin-service-tool` is installed to.

The same logic applies to the update process. Do not update `plugin-service-tool` without doing the same for `plugin-service-tool`. This limitation will be fixed with [#1](https://github.com/ligoj/ligoj/issues/1)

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
