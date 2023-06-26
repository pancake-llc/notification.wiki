Simple api to push notification in game

First you need to create a notification channel that can be used through the menu

`Create` > `Pancake` > `Misc` > `Notification Channel`

![image](https://github.com/pancake-llc/notification/assets/44673303/192e3987-7e37-47f6-ac8d-5b268988e886)

- Identifier : Unique identifier for the channel
- Minute: Delay time will send notification
- Repeat: Does the notification repeat or not?
- Big Picture: If true this channel will use Name Picture value to fetch image from StreamingAsset to display as big picture
- Name Picture: File bigpicture must be place in folder StreamingAsset, Name Picture must contains file extension ex .jpg. If it's in a subfolder in a streaming asset, NamePicture must include the relative path

Datas : Contains a list of titles and messages that can be displayed on this channel if more than 1 when scheduled, it will randomize the value in the array to select title and message