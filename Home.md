### The OzoneMap environment is composed of three major components:

* [Data Consumption](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/wiki/Data-Consumption) (move data from TCEQ into database)
* [Data Interpolation](https://github.com/DataAnalyticsinStudentHands/OldOzoneMap/wiki/Data-Interpolation) (generate grid, contour, updating tables for viewers)
* Web (ozone viewer API, tools  and Drupal)

### Notes: Web hosting

The server runs on an EC2 instance in the AWS cloud. The instance public IP address is 54.213.117.196.

[GoDaddy](https://sso.godaddy.com/) is used for Domain Management.

www.houstoncleanairnetwork.com points to 173.201.243.1 via a DNS Zone file.

www.houstoncleanairnetwork.org is forwarded to http://www.houstoncleanairnetwork.com

www.texascleanairnetwork.org points to 54.213.117.196 via Nameserver settings.

www.texascleanairnetwork.com is forwarded to http://texascleanairnetwork.org

We used to have service from [MaxCDN](https://www.maxcdn.com/) where we had created a Pull Zone and got a subdomain provided by MaxCDN. This pull zone pulled from 54.213.117.196 (see [https://raw.githubusercontent.com/DataAnalyticsinStudentHands/OldOzoneMap/master/Screen%20Shot%202016-08-13%20at%208.53.08%20AM.png](original settings) in a screenshot)

`> nslookup houstoncan.airalliancehoust.netdna-cdn.com`
`Server:		8.8.8.8`
`Address:	8.8.8.8#53`

`Non-authoritative answer:`
`Name:	houstoncan.airalliancehoust.netdna-cdn.com`
`Address: 108.161.188.225`


