**Using VM: docker01**

💡 docker and docker-compose should already be installed to continue. You should also have a discord account and discord server ready to go!


## Creating a bot
Head over to Discord’s Developer Portal. Under the Applications tab, click the “New Applications” button next to your profile photo.

![image](https://user-images.githubusercontent.com/70721251/110192159-641f4900-7dfa-11eb-9af9-1632dd011338.png)

![image](https://user-images.githubusercontent.com/70721251/110192170-70a3a180-7dfa-11eb-96c1-c5d990bb6ca1.png)

Then, enter in your bot name and any additional general information you want to.

![image](https://user-images.githubusercontent.com/70721251/110192186-8749f880-7dfa-11eb-8b4c-e348cb97a46e.png)

### Obtaining your bot token

Now, navigate to the “Bot” tab on the left side of your screen in the menu. 

![image](https://user-images.githubusercontent.com/70721251/110192236-bf513b80-7dfa-11eb-9bea-66649aa23891.png)

In the Bot screen under “Build a bot”, click the add bot button.

![image](https://user-images.githubusercontent.com/70721251/110192243-cbd59400-7dfa-11eb-87e0-80f0fb44ee94.png)

And then confirm by clicking “Yes, do it!”

![image](https://user-images.githubusercontent.com/70721251/110192273-ed368000-7dfa-11eb-90c9-4d001912c2e7.png)

Now, you can obtain your token for the docker portion! 

![image](https://user-images.githubusercontent.com/70721251/110192287-050e0400-7dfb-11eb-8ee0-2d6e82ec07b4.png)


*Note*: before running the container, make sure these settings under the bot tab are selected! It won’t work without it.

![image](https://user-images.githubusercontent.com/70721251/110192292-10612f80-7dfb-11eb-9e32-f44710dab251.png)

## Setting up the download
To set up this bot, we followed this github by PhasecoreX!

https://github.com/PhasecoreX/docker-red-discordbot

Run the following command in docker01:
> `docker run -v /local_folder_for_persistence:/data -e TOKEN=bot_token -e PREFIX=. phasecorex/red-discordbot`

You can also specify this information as docker-compose.yml file like this:

![image](https://user-images.githubusercontent.com/70721251/110192369-9aa99380-7dfb-11eb-9030-97f9fdfdae22.png)

## Running the container

Run the docker-compose up -d and you should see this message:

![image](https://user-images.githubusercontent.com/70721251/110192388-c75dab00-7dfb-11eb-8bc6-f4c0174ad7b7.png)

After the container is downloaded, there will be an invite link below the “Red-Discord Bot” title. Use that link to invite your bot to your server, and start using it!

![image](https://user-images.githubusercontent.com/70721251/110192397-da707b00-7dfb-11eb-85c7-a3793945e320.png)

![image](https://user-images.githubusercontent.com/70721251/110192405-efe5a500-7dfb-11eb-87f5-bd7ba42e230d.png)

## References
1. https://www.writebots.com/discord-bot-token/#:~:text=A%20Discord%20Bot%20Token%20is,generate%20a%20Discord%20Bot%20Token.
1. https://github.com/PhasecoreX/docker-red-discordbot
1. https://hub.docker.com/r/jonasbonno/discordbot

