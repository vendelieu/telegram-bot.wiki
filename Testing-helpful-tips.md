# Contributing testing tips
# Env variables

For the tests to work properly, you need to add some parameters to the environment, which can be done through the Intellij Idea settings.

To do this, click on run/configuration popup.

![image](https://user-images.githubusercontent.com/3987067/210160159-9302dda8-eea6-4e3e-9f7c-b5e74424d106.png)

Select Edit configurations.

![image](https://user-images.githubusercontent.com/3987067/210160173-2419e11b-be4a-4910-bae5-e5b34b0e85e2.png)

Then -> Edit configuration templates...

![image](https://user-images.githubusercontent.com/3987067/210160185-377bbc2d-162f-4186-b19e-b7bf425ceb29.png)

Select Gradle/Kotest and add variables

![image](https://user-images.githubusercontent.com/3987067/210160191-9e6b34d6-2de5-4e16-b603-79b788ee4a9e.png)

The following parameters are required for complete tests

![image](https://user-images.githubusercontent.com/3987067/210160222-9655f75e-96c0-49f6-95d6-212e6d057572.png)

these settings will not be sent anywhere from your computer.

# Parameters

* BOT_TOKEN - token that you get after registering a bot through [@BotFather](https://t.me/BotFather).
* BOT_ID - the first part of your token received #########:XxXxxxXxxxxXXXx ( part before : )
* TELEGRAM_ID - Your Telegram ID, it can be found out e.g. through a [bot](https://t.me/my_id_bot)
 (note that in order for everything to be successful, you need to start a dialog with the created bot (e.g. send the command /start))
