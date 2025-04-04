# 1. Generate JSON via Python script;

Open "achievements_generator.py". To make file, generator require to write main name of your achievement, short description and Godot's path to icon.

![example1](https://imgur.com/O4wqhHP.png)

Easiest way to get path is pressing right mouse button to you icon and press "copy path".

![copy_path_example](https://imgur.com/kLXqxNx.png)

Icon size must be: 150x150px

![icon_folder_example](https://imgur.com/uVvWaSb.png)

# 2. Place your new "achievements.json" in the "res://gd_achievements" folder

As you can see, the structure of JSON file is simple and you can use fields like you want.

![json_example](https://imgur.com/WGwuDZ3.png)

The mandatory default fields are:

- `name: String` - The name of your achievement
- `goal: int` - The maximum progress of your achievement, at which point it'll be marked as achieved (only for progress achievements)
- `current_progress: int` - The current progress of your achievement. (only for progress achievements. in your file, it should always be set to 0)
- `icon_path: String` - The path of the icon that shows up in the achievement notification
- `achieved: bool` - Wether or not the achievement is complete

You can add or remove the others to your liking.

# 3. Open your Godot project, place "AchievementNotifications" node to scene you want

![node_add_example](https://imgur.com/UQnBXmU.png)

Also, you can change additional node's options from Inspector:

- `Show Time` - How much time achievement's notficaton will shown in seconds;
- `Show End Time` - Time between when the end animation starts playing and when the AchievementSystem will delete the notification node;
- `Global Sound` - What sound will play for all achievements;
- `Global Sound Volume`.
- `Grow direction` (Up, Down, Left, Right) - The relative position where other achievements will show up if more than one would appear at the same time
- `Position` (Top Left, Bottom Left, Top Right, Bottom Right) - The position on the screen where your achievements will start appearing

![node_example](https://imgur.com/ToTLIMN.png)

To get the achievements, you will need to call the singleton `AchievementManager`. There are two functions you can use, depending on the type of achievement you're handling.

- `progress_achievement(key, progress)` - If your achievement has a progression number (i.e., die 100 times), you can call this function with the amount you want to add to the progress. It checks the `current_progress` of an achievement against it's `goal`, if it's higher, it will trigger the notification and mark your achievement as `achieved: true`
- `unlock_achievement(key)` - Instantly unlocks an achievement (if it's not already unlocked) and triggers the notification

More info about API functions you can read in [achievement manager API section](https://github.com/5FB5/gd-achievements/wiki/Achievement-Manager-API)

![code](https://imgur.com/sMhvf6T.png)

As a result you'll see something like this

![ingame_example](https://imgur.com/24MtHit.png)