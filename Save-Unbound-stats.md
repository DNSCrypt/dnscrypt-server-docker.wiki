To collect and save the Unbound statistics on your host - outside of the container - execute the following command

    docker exec dnscrypt-server /opt/unbound/sbin/unbound-control stats_noreset > /tmp/unbound-stats.txt