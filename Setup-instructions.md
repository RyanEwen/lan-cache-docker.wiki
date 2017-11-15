1. Install Docker if you don't have it:

    ```
    curl -sSL https://get.docker.com | sudo bash
    sudo usermod -aG docker your-user
    ```

1. Install Docker Compose if you don't have it:
    ```
    sudo curl -o /usr/local/bin/docker-compose -L "https://github.com/docker/compose/releases/download/1.15.0/docker-compose-$(uname -s)-$(uname -m)"
    sudo chmod +x /usr/local/bin/docker-compose
    ```

1. Clone this repo onto a volume with lots of storage space:

    ```
    git clone https://github.com/RyanEwen/lan-cache-docker.git
    ```

1. Build docker images and spawn container instances:

    ```
    cd lan-cache-docker
    docker-compose up -d
    ```

    The containers will start up automatically at each boot, unless manually stopped.

1. Test (optional but recommended). See [How to test](https://github.com/RyanEwen/lan-cache-docker/wiki/How-to-test).

1. Direct traffic to the caching server:
    * Configure your router to use your caching server IP for DNS.
    Some routers allow you to change the DNS server IPs on the WAN settings page. Failing that, check the LAN settings page. You can also point machines directly to the caching server individually by changing their individual DNS settings instead.