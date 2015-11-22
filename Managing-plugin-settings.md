# Plugin settings

Although the WebHook room for this integration plugin is only one and notification per-user doesn't make any sense here, you still need to create a typical Notifier rule for this plugin. The recommended way is to create one for the root/admin user and disable it for other user:

![Example of the Notifier Rule setup](https://github.com/it-committed/glip-notificator/blob/master/doc/Notification%20Rules%20Example.png)

The settings for the Templates are located at the Administration -> GlipNotificator page:

![Settings Example](https://github.com/it-committed/glip-notificator/blob/master/doc/SettingsExample.png)

The empty text areas mean that even if those event properly configured at the Notifier Rule page, message (JSON) won't be send to the Glip. So, it is possible to switch off the whole plugin but also separate events.

This plugin is using [Freemarker](http://freemarker.incubator.apache.org) java template which is used in the TeamCity itself. So, theoretically anyone can use all template engine power. 

To see the variables available for the notification templates, you can check this [class](https://github.com/it-committed/glip-notificator/blob/master/src/main/java/com/it/committed/tc/glip/notification/template/TemplateModel.java).