Welcome to the `netflix-proxy` wiki!

See a full list of articles (`pages`) on the right-hand side.

Some common issues:
```
* Doesn't work on my <insert device name here>: does your device support SNI, check https://sni.velox.ch/
* Still doesn't work: check your clock, make sure it is synchronised with something accurate (e.g. your iPhone)
* Internet is down: maybe your public IP has changed, update iptables rules on the VPS
* Netflix says I am using a proxy: go to http://ipinfo.io/ and make sure you VPS IP is displayed
* Netflix still says I am using a proxy: make sure you've built your VPS with IPv6 enabled
* Hulu says I am not in the US: try a different hosting provider
* Netflix still says I am using a proxy: try in a web browser (i.e. Chrome)
* Netflix still says I am using a proxy!: add nflxvideo.net to zones.override and restart your VPS
* Netflix still says I am using a proxy!!: logout, clear browser cookies, content-license and cached images files, log back in and create a new Netflix profile
* Netflix still says I am using a proxy!!!: try a different hosting provider
* Netflix still says I am using a proxy!!!!: move to the US, sorry :)
```
If you have any questions/issues, please open an [issue](https://github.com/ab77/netflix-proxy/issues/new), contact me [privately](http://stackoverflow.com/questions/12686545/how-to-leave-a-message-for-github-com-user/12687679#12687679) or join `#netflix-proxy` on [freenode](https://webchat.freenode.net/?channels=netflix-proxy).