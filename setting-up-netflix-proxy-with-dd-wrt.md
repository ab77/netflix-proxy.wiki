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

Notice I included an ip for secure.hulu.com, this is a useful IP that solves issues some people might be having logging into hulu from some devices such as android, roku and chromecast.
Speaking of devices, Some devices have a hardcoded DNS, for example the chromecast and Roku.
We can redirect all traffic to public DNS servers such as 8.8.8.8 and 8.8.4.4 using iptables.

Go to `Administration > Commands`
In Commands copy and paste this and put in your proxies ip, this should even work for 'tagged' accounts.

      iptables -t nat -A PREROUTING -d 8.8.8.8 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 8.8.4.4 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 8.8.8.8 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 8.8.4.4 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 23.246.0.0 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 209.244.0.3 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 108.175.0.0 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 45.57.0.0 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 185.2.0.0 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 198.38.0.0 -j DNAT --to-destination youproxiesiphere
      iptables -t nat -A PREROUTING -d 198.45.0.0 -j DNAT --to-destination youproxiesiphere

Now click on 'Run Commands" and then click on "Save Firewall", you may also need to reboot the router for it to work.

Alternatively you can just redirect all DNS requests a specific devices makes with just two new rules

      iptables -t nat -I PREROUTING -i br0 -s yourdevicesiphere/25 -p tcp --dport 53 -j DNAT --to youproxiesiphere
      iptables -t nat -I PREROUTING -i br0 -s yourdevicesiphere/25 -p udp --dport 53 -j DNAT --to youproxiesiphere



This can also be done via the terminal by using ssh, if you have a good router then you do not necessarily need a dd-wrt compatible router, a lot of non dd-wrt routers use DNSmasq and iptables but you have to access it via the CLI.