## Updating service URLs to cache
1. Update the Dnsmasq conf file (`data/conf-enabled/<relevant-service>.dnsmasq.conf`) with the new URLs to be handled by the caching machine.
1. Update the approriate NGINX conf (`data/conf-enabled/<relevant-service>.nginx.conf`) with the same URLs to cache.
1. Recreate the containers to pull in the changed conf files (doesn't remove cache or rebuild the docker images):
    ```
    docker-compose down
    docker-compose up -d
    ```

## Adding a new service to cache
1. Update the Dnsmasq conf file (`data/conf-enabled/<new-service>.dnsmasq.conf`) with the new URLs to be handled by the caching machine. I suggest using `origin.dnsmasq.conf` as a template.
1. Create a new NGINX conf (`data/conf-enabled/<new-service>.nginx.conf`) with the same URLs to cache. I suggest using `origin.nginx.conf` as a template.
1. Create a new cache subdirectory (`data/cache/<new-service>`) with a `.gitignore` file and make sure the `proxy_cache_path` setting in your new NGINX conf matches.
1. Recreate the containers to pull in the changed conf files (doesn't remove cache or rebuild the docker images):
    ```
    docker-compose down
    docker-compose up -d
    ```