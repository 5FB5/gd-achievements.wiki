If you want to customize your notifications, you can create your own to replace the default one. You can modify the one in `gd-achievements/achievements_notification.tscn` or create a new one with the same name.
The AchievementSystem will automatically call the following methods on your custom notification, so it must include them in a script on the root node:

- `set_achievement(achievement)` - This function will pass the achievement data when the notification is triggered. This way you can programatically set the name, icon, or whatever custom property you have added to the notification.
- `on_show()` - This function will be called when the notification appears on screen, in case you want to trigger an animation
- `on_hide()` - This function will be called before the notification leaves the screen, in case you want to trigger an animation