<h1>Plex is buffering</h1>

<h2>First Step</h2>

The first step is to figure out which of the known options you are having.

1. The movie is playing, and then buffers, and does a continuous cycle of this
>* If this is the case <b>[Click Here](#streamBuffer)</b>
2. The movie never begins to play, but shows a spinning circle
>* If this is the case <b>[Click Here](#neverStarts)</b>
3. If the movie does not play, but shows an error, GO HERE

<b>If you do not see the listed issue you are having here, or on the error message page, please report it</b>


----

<h2><a name="streamBuffer">Stream Buffer</a></h2>

If you are having this issue, this could be caused by a few things.

>* Poor Internet Connection
>* Too many resources being used on the Server
>* You are Transcoding your video or audio
>* Your device could use a restart

What Steps You Should Take

>1. Restart the device that you are using
>> This can sometimes refresh the internet connection, and create a stronger signal
>> <b>If this does not work, move onto the next step</b>

>2. Restart your router
>> Sometimes there can be a bottleneck, and a simple restart will cure this issue
>> <b>If this does not work, move onto the next step</b>

>3. At this time, we do not have a tool to show you if you are transcoding
>> Please reach out to the administrator, and he can verify if you are
>> This issue would not be something that you can correct, as you will be using too much bandwidth

>4. If all the above options do not resolve your issue, the network administrator will have to clean out the resources on the Server
>> This pauses all new movie additions, any request of a movie you have will be put on hold until 3am when a script restarts those services.

---- 

<h2><a name="neverStarts">Your Movie Never Starts</a></h2>

If your movie never starts, here are a few steps that you can follow to resolve the issue on your own

1. Restart your current device
> * Certain devices have a power cable for easy restarting (Roku, Apple TV, Chromecast)
>* If you unplug the device from the power, leave it unplugged for no less than 20 seconds
>* Plug the power back in, and test if the movie is working
2. Check your internet connection
>* You can do this, by visiting a speed testing website. I have provided two links for the two best testing sites below
>>1. <a href="https://www.speedtest.net/" target="_blank"><b>Speedtest dot net</b></a>
>>2. <a href="https://speedof.me/" target="_blank"><b>Speedof dot me</b></a>
3. If your internet speed is below 30MBps you may be experiencing slow internet speeds. 
>* You can try restarting your router to help speed up your internet connection
>* We also suggest changing your routers DNS Resolvers to something a little faster than your ISP's default.
>* You can see what DNS Resolvers you are using with these commands:
* For Windows, open CMD & use this command `ipconfig /all | findstr "DNS\ Servers"`
* For Mac, open Terminal & use this command `cat /etc/resolv.conf | grep nameservers`
* If you are using a Linux machine, please reach out to the administrator for your command
* If you are not using `1.1.1.1` `8.8.8.8` or `9.9.9.9` for your DNS Servers, set them up with one of the two options provided below
>1. <a href="https://developers.cloudflare.com/1.1.1.1/setting-up-1.1.1.1"><b>Cloudflare DNS (Widely considered the fastest DNS Server)</b></a>
>2. <a href="https://www.quad9.net/"><b>Quad 9 (Provides a video tutorial on how to set this up)</b></a>
4. If your internet connection appears to be fine, and you have gone through the above steps, please contact the administrator