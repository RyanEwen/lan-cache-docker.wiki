1. Install Docker if you don't have it:

    ```
    curl -sSL https://get.docker.com | sudo bash
    sudo usermod -aG docker your-user
    ```

1. Install Docker Compose if you don't have it:
    ```
    latest_compose_url=$(curl -s -L https://github.com/docker/compose/releases/latest | egrep -o "/docker/compose/releases/download/[0-9\.]*/docker-compose-$(uname -s)-$(uname -m)")
    sudo curl -o /usr/local/bin/docker-compose -L "http://www.github.com$latest_compose_url"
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

1. Direct network traffic to your cache server:
    * Configure your router to use the cache server as a DNS server.
    Some routers have this setting on WAN settings page. Failing that, check the LAN settings page.
    * Alternatively you can configure individual machines by changing the DNS server address in their network settings.