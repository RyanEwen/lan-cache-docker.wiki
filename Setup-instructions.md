1. Install Docker if you don't have it:

    ```
    curl -sSL https://get.docker.com | sudo bash
    sudo usermod -aG docker $USER
    ```

1. Install Docker Compose if you don't have it:
    ```
    COMPOSE_VER=$(curl -s -o /dev/null -I -w "%{redirect_url}\n" https://github.com/docker/compose/releases/latest | grep -oP "[0-9]+(\.[0-9]+)+$")
    sudo curl -o /usr/local/bin/docker-compose -L http://github.com/docker/compose/releases/download/$COMPOSE_VER/docker-compose-$(uname -s)-$(uname -m)
    sudo chmod +x /usr/local/bin/docker-compose
    sudo curl -L https://raw.githubusercontent.com/docker/compose/master/contrib/completion/bash/docker-compose -o /etc/bash_completion.d/docker-compose
  
    ```

1. Clone this repo onto a volume with lots of storage space:

    ```
    git clone https://github.com/RyanEwen/lan-cache-docker.git
    ```

1. Check for and disable or reconfigure any existing services that listen on port 53, 80, or 443. To check:

    ```
    netstat -plnt
    ```
    How to handle any services you might find will depend on your use case. For cases where systemd-resolved is already listening on port 53, you may find the first answer at https://unix.stackexchange.com/questions/304050/how-to-avoid-conflicts-between-dnsmasq-and-systemd-resolved useful.

1. Build docker images and spawn container instances:

    ```
    cd lan-cache-docker
    docker-compose up -d --build
    ```

    The containers will start up automatically at each boot, unless manually stopped.

1. Test (optional but recommended). See [How to test](https://github.com/RyanEwen/lan-cache-docker/wiki/How-to-test).

1. Direct network traffic to your cache server:
    * Configure your router to use the cache server as a DNS server.
    Some routers have this setting on WAN settings page. Failing that, check the LAN settings page.
    * Alternatively you can configure individual machines by changing the DNS server address in their network settings.