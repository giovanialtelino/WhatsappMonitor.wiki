First you need to download the Github zipfile and extract it to a folder in your computer.

![Github download](https://github.com/giovanialtelino/WhatsappMonitor/blob/master/Github-WIKI/Screenshot_2020-09-16%20giovanialtelino%20WhatsappMonitor.png)

You should get the files below

![files extracted](https://github.com/giovanialtelino/WhatsappMonitor/blob/master/Github-WIKI/Screenshot%20from%202020-09-16%2021-05-30.png)

Before using docker-compose, you must do at least one Whatsapp backup, look here for [export chat history](https://faq.whatsapp.com/android/chats/how-to-save-your-chat-history).

Open your file and take a look about how it's your datetime setting.
![hidden bruce's name](https://github.com/giovanialtelino/WhatsappMonitor/blob/master/Github-WIKI/Screenshot%20from%202020-09-16%2021-06-12.png)

You must change your docker-compose.yml file to match it, for example if you are from the USA just switch the dd with the MM.
![docker-compose-date](https://github.com/giovanialtelino/WhatsappMonitor/blob/master/Github-WIKI/Screenshot%20from%202020-09-16%2021-07-30.png).

Another step is to define the location where PostgreSQL will store your data, you must use an absolute path and just change the part before the ":".
![postgresql storage location](https://github.com/giovanialtelino/WhatsappMonitor/blob/master/Github-WIKI/Screenshot%20from%202020-09-16%2021-07-35.png).

If you need to, you can also change the public accessible port of Blazor, just change the "7001"
![blazor port](https://github.com/giovanialtelino/WhatsappMonitor/blob/master/Github-WIKI/Screenshot%20from%202020-09-16%2021-07-51.png).

Now it's the easy part, just open your terminal in the folder were the files are, and type "docker compose up -d".
The -d will allow you to close your terminal without shutting down the system. If you need to take it down later just type "docker compose down".
Keep in mind that the files would still be in the system, if you also want to remove your PostgreSQL data you must remove the folder which you defined in docker-compose.yml.

And also, the first time you run it with compose, it may take a while, because it will download the dotnet-core sdk (since the project is published inside docker) and runtime and also the postgresql image.


