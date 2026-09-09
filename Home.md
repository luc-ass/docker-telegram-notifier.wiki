# Documentation

Everything beyond the quick start in the
[README](https://github.com/luc-ass/docker-telegram-notifier#readme).

| Page | What it covers |
| :--- | :--- |
| [Basic setup](Basic-Setup) | Create the bot, run the container, add a healthcheck |
| [Environment variables](Environment-Variables) | Every variable the notifier reads |
| [Container labels](Container-Labels) | Every label the notifier reads |
| [Filtering containers](Filtering-Containers) | Blacklisting and whitelisting |
| [Chats, topics and threads](Chats-and-Topics) | Global routing and per-container overrides |
| [Remote docker and proxies](Remote-Docker-and-Proxy) | `DOCKER_HOST`, TLS certificates, outbound proxy |
| [Secrets](Secrets) | Keeping the bot token out of the environment |
| [Custom message templates](Custom-Templates) | Rewriting the notification texts |
| [Securing the docker socket](Securing-the-Docker-Socket) | Why `:ro` is not enough, and what to do instead |
