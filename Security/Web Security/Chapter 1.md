
# Internet Protocol Suite

> many protocols

mainly uses TCP , UDP


#### Internet Protocol Addresses

(ISPs tend to rotate IP addresses for clients
periodically.)

```
IP addresses are binary numbers, generally written in IP version 4
(IPv4) syntax, which allows for 232 (4,294,967,296) addresses. Google’s
domain name server, for instance, has the address 8.8.8.8. Because IPv4
addresses are getting used up at a rate that isn’t sustainable, the internet is
shifting to IP version 6 (IPv6) addresses to allow for more connected devices,
represented as eight groups of four hexadecimal digits separated by colons
(for example: 2001:0db8:0000:0042:0000:8a2e:0370:7334).
```

This
caching behavior means that new domains or changes to existing domains
take a while to propagate on the internet. Exactly how long this propaga-
tion takes is controlled by the time-to-live (TTL) variable, which is set on the
DNS record and instructs DNS caches when to expire the record

> DNS caching enables a type of attack called DNS poisoning, whereby a local DNS cache
is deliberately corrupted so that data is routed to a server controlled by an
attacker.


## Application Layer protocol 

> built on top of tcp or udp ,to interpret data


For example, emails are sent using the Simple Mail Transport Protocol
(SMTP), instant messaging software often uses the Extensible Messaging
and Presence Protocol (XMPP), file servers make downloads available
via the File Transfer Protocol (FTP), and web servers use the HyperText
Transfer Protocol (HTTP). Because the web is our chief focus, let’s look
at HTTP in more detail


![[Pasted image 20261222144106.png]]

> GET requests for doing anything other than retrieving resources are vul-
nerable to cross-site request forgery attacks


```
Session information contained in cookies is a juicy target for hackers.
If an attacker steals another user’s cookie, they can pretend to be that user
on the website. Similarly, if an attacker successfully persuades a website to
accept a forged cookie, they can impersonate any user they please. 
```

#### Encryption

Using TLS -> https



