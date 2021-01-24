# Using Cloud SQL proxy
Change hostname to 127.0.0.1

**_then skip to_**

### Below define('DB_COLLATE', ''); add the following.

`define('FORCE_SSL_ADMIN', true);
if (strpos($_SERVER['HTTP_X_FORWARDED_PROTO'], 'https') !== false)
    $_SERVER['HTTPS']='on';`

## IMPORTANT NOTES:

**_When you activate the GCP API add on, you must add the IP address to your MySQL list of allowed addresses._**

### Configure DNS and Setup Cloud CDN:
1. Copy the external IPV4 address from the load balancer to the A record.
2. Copy the external IPV6 address from the load balancer to the AAAA record

### Under Connections: 
add network >> add your external IPV4 address (the load balancer's address) as a public IP address. 

### Under SQL >> Overview: 
edit instance >> select high availability
SQL>> Overview >> find instance connection name and replace it in step "Cloud SQL Proxy connection"

_Domain name for CDN step might cause conflicts (in zone details) The name servers of your domain have to be the same as that of your DNS. This is an automated step, use namecheap._