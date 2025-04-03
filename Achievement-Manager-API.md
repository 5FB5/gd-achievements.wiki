# All methods can be called from the AchievementManager singleton:

* ```progress_achievement(key, progress)``` - **Set progress value for an achievement**

* ```unlock_achievement(key)``` - **Unlock an achievement and call notification**

* ```get_all_achievements()``` - **Returns a dictionary (indexed by key) of all the achievements you have in the game**

* ```get_achievement(key)``` - **Returns the full dictionary of your achievement. the mandatory data an achievement has is:**
    * `key: String` - _The key of your achievement (same as the one you used to get the achievement)_
    * `name: String` - _The name of your achievement_
    * `goal: int` - _The maximum progress of your achievement, at which point it'll be marked as achieved (only for progress achievements)_
    * `current_progress: int` - _The current progress of your achievement (only for progress achievements)_
    * `icon_path: String` - _The path of the icon that shows up in the achievement notification_
    * `achieved: bool` - _Wether or not the achievement is complete_
    * `reset_achievements()` - _Debug function, resets all received achievements by setting "achieved" field to 0 for all achievements._