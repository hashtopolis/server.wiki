## How notifications work

Hashtopussy is able to notify about things that happen around it. So if you want to know when a hash got cracked, or if a new task was created etc., just let Hashtopussy notify you and you're up to date! Notifications are accessible on the menu with `My Account -> Notifications`. These will be your personal notifications, so no other user can see what notifications you configured or what you entered there.

Hashtopussy includes currently the following available notification types:

* **Email**: Just a simple text notification sent to an email you can set.
* **ChatBot**: Notification which will be sent via curl to a chat program like Slack, Mattermost etc. (Tested on Mattermost)
* **Example**: This is basically just an example notification which is designed to demonstrate how a notification type can be defined. It's not very useful.

When you want to add a notification, you can configure some things:

* **Trigger Action**: There you set on what action you want the notification to be issued. For detailed explanations of actions see the list below. If available you see a second dropdown where you can apply the selected action to either ALL of the objects (for example if you want to get notified no matter on which task it happened) or you can just set it to a specific one.
* **Executed Notification**: There you just simply select the notification you want.
* **Receiver**: Depending on the type of notification you have to enter different things. If you set an Email notification, you need to enter the Email address you want to use there. If you use a ChatBot you should enter the payload URL there.

## How to create own notification type

TODO: explain what needs to be done to create own notification type