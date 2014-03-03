### Desired Setup
https://www.digitalocean.com/community/articles/how-to-set-up-and-test-dns-subdomains-with-digitalocean-s-dns-panel
You have multiple droplets, each with a different IP:

* WebDropLet on 1.2.3.4
* ApiDropLet on 5.6.7.8
* Each droplet serves a different purpose:

WebDroplet is a small droplet of 512MB/1CPU, serving simple, static webpages.
ApiDroplet is a medium droplet of 4GB/2CPUs, serving API requests (or doing other intensive operations).

The following domain naming is desired:

myserver.com points to WebDroplet (1.2.3.4)
www.myserver.com points to WebDroplet (1.2.3.4)
*.myserver.com points to WebDroplet (1.2.3.4) (i.e. any other subdomain, including user typos)
Except "api.myserver.com" points to ApiDroplet (5.6.7.8) & "*.api.myserver.com points to ApiDroplet (5.6.7.8)" (i.e. any sub-sub domain under api.myserver.com).
