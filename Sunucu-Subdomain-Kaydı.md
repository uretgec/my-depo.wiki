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

The following information will be shown (your IP addresses, Domain name and Droplets will be different):
![](https://raw.github.com/uretgec/my-depo/blob/master/dns/img1.png)

Click on VIEW (The magnifying glass next to the "myserver.com" domain name) to view the domain records:
![](https://raw.github.com/uretgec/my-depo/blob/master/dns/img2.png)

Click on Add Record, select A record, enter "api" (or your desired sub-domain name) and the IP address of your droplet (5.6.7.8 in the example below):
![](https://raw.github.com/uretgec/my-depo/blob/master/dns/img3.png)

NOTE: There is no dot after the name api
Click CREATE to add the new DNS record. Your records will look like so:
![](https://raw.github.com/uretgec/my-depo/blob/master/dns/img4.png)

Click Add Record again, select CNAME, enter "*.api" (or your desired sub-domain name) and the fully-qualified name of your droplet (api.myserver.com. in the example below):
![](https://raw.github.com/uretgec/my-depo/blob/master/dns/img5.png)

NOTE: The is no dot after the "*.api`" -- there is a dot after the fully-qualified domain name (api.myserver.com.)

Click CREATE to add the new DNS record.
![](https://raw.github.com/uretgec/my-depo/blob/master/dns/img6.png)

`$TTL    1800
@       IN  SOA NS1.DIGITALOCEAN.COM.   hostmaster.myserver.com. (
            1383769599 ; last update: 2013-11-06 20:26:39 UTC
            3600 ; refresh
            900 ; retry
            1209600 ; expire
            1800 ; ttl
            )
             IN      NS      NS1.DIGITALOCEAN.COM.
                     NS      NS2.DIGITALOCEAN.COM.
                     NS      NS3.DIGITALOCEAN.COM.
@   IN A    1.2.3.4
api IN A    5.6.7.8
*   CNAME   @
*.api   CNAME   api.myserver.com.`