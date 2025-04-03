In order to upgrade, please do the following:

- **Copy your personal files from addons/gd-achievements** (If you added new sounds or icons to this folder, move them somewhere else if you want to keep them. Also, move your achievements.json file to the root folder once more)

- **Remove the old gd-achievements version** (Simply remove `addons/gd-achievements` and `achievements_generator.py` if you still have them)

- **Install new version** (see "How to install in your project?")

- **Run achievements_generator.py in the same folder as your achievements.json**

If you followed these steps correctly, both these files should be in the root folder of your project. If they aren't, make sure to move them accordingly.
When you run achievements_generator.py with an old achievements.json file, you will get a prompt asking you if you'd like to update it. You will be asked to provide a new `key` for each achievement. You may also update the `icon_path` here, if you wish.

![update achievements](https://imgur.com/K5At6id.png)

- **Move your achievements.json file to the `gd-achievements` folder**
  (NOT the `addons/gd-achievements` folder, the new one created in the root)
