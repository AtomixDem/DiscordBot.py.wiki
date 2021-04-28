In this Wiki we see how to run a Discord Bot with my personal file. This Python script is the basis for making a Discord Bot, in the future I will add other files with more action for the bot to execute (kick, ban, mute, etc.). These files that I will publish you can use them as you wish without any limit. If you want to advise me on what to do to the bot or if you have any problems, feel free to write me. But now let's start with script configuration!

Before installing the libraries and running the script, make sure you have created a discord application with a bot! To find the bot token, go to the Discord developers panel: "https://discord.com/developers/applications":https://discord.com/developers/applications


First, it is always best to update the system before installing any packages (this package and library installation guide is mainly for Ubuntu).
Write this code in the terminal of your Pc or the machine what the bot is running:

<pre><code>$ sudo apt-get update</code></pre>

After updating the system, we install the pip3 package which will allow us to install all the python libraries.
If you have already installed this package, feel free to skip this step and go to the next.

<pre><code>$ sudo apt-get -y install python3-pip</code></pre>

To make sure the package has been installed correctly, we run this command to see its version:

<pre><code>$ pip3 --version</code></pre>

***

For the first things, we installing the Discord library. Without this library the bot cannot work, so make sure you have followed the guide well and installed everything correctly. Write this code in the terminal of your Pc or the machine what the bot is running:
<pre><code>$ pip3 install discord</code></pre>

Great! If you have executed all the commands I wrote to you, you are ready to start your bot.
Place the DiscordBot.py file somewhere on your PC and run this command (remember to replace "Desktop" with the name of the folder where your file is located and replace "Name" with the username of the account you are using on your computer):

<pre><code>$ python3 /home/Name/Desktop/DiscordBot.py</code></pre>

At this point you should see the message: *The bot is starting up...*
Shortly after, the message should appear: *BotName#Id ONLINE (ID NumberID)*
If these two words appeared to you, it means that the bot is online and ready to execute your commands!

If you have any problems with installing the package, library or starting the bot, write me "here":https://github.com/AtomixDem/DiscordBot.py/issues.