If there is the need to rename your existing resolver (provider name) start a Bash session in your container

`docker exec -it <containername> bash`

and edit the _provider_name_ file - pay attention, it's a single-line file

`vim /opt/dnscrypt-wrapper/etc/keys/provider_name`

Now restart the container or even just the _dnscrypt-wrapper_ process.

If your resolver is public don't forget to adapt (columns 'Name' and 'Provider name') the [server list](https://github.com/DNSCrypt/dnscrypt-resolvers/blob/master/v2/public-resolvers.md) and submit a [pull request](https://github.com/DNSCrypt/dnscrypt-resolvers/pulls).


