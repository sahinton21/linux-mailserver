## Mail Server with Mailgun SMTP Relay
### Install Postfix and OpenDMIK
Update available packages list - `sudo apt update`
`sudo apt install postfix opendkim opendkim-tools mailutils`. Choose internet site during setup and enter any hostname

### Sign up for Mailgun's Free Trial
Use their sandbox domain to test things out before using a real domain.

### Configure Postfix to Relay with Mailgun
Edit `/etc/postfix/main.cf` to include your domain and mailgun info:

```
myhostname = ubuntu-desktop
mydomain = yourdomain.com
myorigin = $mydomain

relayhost = [smtp.mailgun.org]:587
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = ash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_tls_security_level = enrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-cetificates.crt
```

Add a credentials file with your mailgun logins
```
sudo nano /etc/postfix/sasl_passwd
```
```
[smtp.mailgun.org]:587 postmaster@yourdomain.com:YOUR_MAILGUN_SMTP_PASSWORD
```

Secure and hash it
```
sudo chmod 600 /etc/postfix/sasl_passwd
sudo postmap /etc/postfix/sasl_passwd
sudo systemctl restart postfix
```

### Set up OpenDKIM
```
sudo mkdir -p /etc/opendkim/keys/yourdomain.com
sudo opendkim-genkey -s mail -d yourdomain.com -D /etc/opendkim/keys/yourdomain.com
sudo chown -R opendkim:opendkim /etc/opendkim
```

Edit `/etc/opendkim.conf`

```
Syslog  yes
Domain  yourdomain.com
Selector    mail
KeyFile /etc/opendkim/keys/yourdomain/com/mail.private
Socket  inet:8891@localhost
Canonicalization    relaxed/simple
Mode    sv
```

Connect it to Postfix - add to `/etc/postfix/main.cf`
```
milter_protocol = 6
milter_default_action = accept
smtpd_milter = inet:localhost:8891
non_smptd_milter = inet:localhost:8891
```

Restart both:
sudo systemctl restart opendkim
sudo systemctl restart postfix

### DNS Records that authorize Mailgun
Add your domain to Mailgun.

Add these files to wherever your domain was registered.

SPF on `yourdomain.com`. Verifies mailgun can send emails from this domain.
`v=spf1 include:mailgun.org -all`

DKIM on `mail._domainkey.yourdomain.com`. The signed key that goes with our mail to make sure receivers know that we signed it.
`sudo cat/etc/opendkim/keys/yourdomain.com/mail.txt`

DMARC on `_dmarc.yourdomain.com`. Tells the receiving server what to do on authentication failures. Send to spam 100% of the time if this is not us.
`v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@yourdomain.com; pct=100; adkim=s; aspf=s`
