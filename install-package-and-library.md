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