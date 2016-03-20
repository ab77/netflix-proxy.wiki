Changing your routers dns settings so that all traffic goes through your proxy is far from ideal and can slow you down in some cases. 

Here is how to make only selected domains go through your proxy if you have dd-wrt.

On your routers web interface go to 
`Services > Services`

Scroll down to DNSmasq and make sure it is enabled

In 'Additional DNSMasq Options' you need to set up what dns you want selected domains to use.

The correct syntax for this is as follows

    strict-order
    log-queries
    server=/secure.hulu.com/208.67.222.222
    server=/hulu.com/youproxiesiphere
    server=/ipinfo.io/youproxiesiphere
    server=/nflxvideo.net/youproxiesiphere
    server=/netflix.com/youproxiesiphere
    server=/nflximg.net/youproxiesiphere
    server=/netflix.com/youproxiesiphere
    server=/nflxext.com/youproxiesiphere
    server=/amazon.com/youproxiesiphere

Click 'Apply Settings', then Click 'Save'

Notice I included an ip for secure.hulu.com, this is a useful IP that solves issues some people might be having logging into hulu from some devices such as android.
Speaking of devices, Some devices have a hardcoded DNS, for example the chromecast and Roku.
We can redirect all traffic to 8.8.8.8 and 8.8.4.4 using iptables.

Go to `Administration > Commands`
In Commands copy and paste this and put in your proxies ip.

      iptables -t nat -A PREROUTING -d 8.8.8.8 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 8.8.4.4 -j DNAT --to-destination youproxiesiphere

Now click on 'Run Commands" and then click on "Save Firewall"

This can also be done via the terminal by using ssh, if you have a good router then you do not necessarily need a dd-wrt compatible router.