### The OzoneMap environment is composed of three major components:

* [Data Consumption](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/wiki/Data-Consumption) (move data from TCEQ into database)
* [Data Interpolation](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/wiki/Data-Interpolation) (generate grid, contour, updating tables for viewers)
* Web (ozone viewer API, tools  and Drupal)

### Notes: Web hosting (retired)

[GoDaddy](https://sso.godaddy.com/) used for Domain Management.

www.houstoncleanairnetwork.com points to 173.201.243.1 via a DNS Zone file.

www.houstoncleanairnetwork.org is forwarded to http://www.houstoncleanairnetwork.com

173.201.243.1 is a the web instance hosted at the same GoDaddy account (hosting name: houstoncleanairnetwork.com). This instance is Drupal based, the Drupal instance pulls data for the ozonemap via the ozoneviewer API hosted on an EC2 in the AWS cloud.

This AWS EC2 is where the data consumption & data interpolation are running. The instance public IP address is 54.213.117.196. The EC2 also hosts 2 Drupal instances for TCAN (Texas Clean Air Network).

www.texascleanairnetwork.org points to 54.213.117.196 via Nameserver settings.

www.texascleanairnetwork.com is forwarded to http://texascleanairnetwork.org

### not used anymore

We used to have service from [MaxCDN](https://www.maxcdn.com/) where we had created a Pull Zone and got a subdomain provided by MaxCDN. This pull zone pulled from 54.213.117.196 

Settings:
[[images/maxCDN.png]]

`> nslookup houstoncan.airalliancehoust.netdna-cdn.com`
`Server:		8.8.8.8`
`Address:	8.8.8.8#53`

`Non-authoritative answer:`
`Name:	houstoncan.airalliancehoust.netdna-cdn.com`
`Address: 108.161.188.225`


