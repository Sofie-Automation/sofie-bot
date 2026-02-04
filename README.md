# Sofie Bot

This is a part of the [**Sofie** TV News Studio Automation System](https://github.com/Sofie-Automation/Sofie-TV-automation/).

A bot for helping out with collaboration on the the Sofie Automation Github org
test test 2

## Setup

```sh
# Install dependencies
yarn

# Build
yarn build

# Run the bot
yarn start
```

## Docker

```sh
# 1. Build container
docker build -t sofie-bot .

# 2. Start container
docker run -e APP_ID=<app-id> -e PRIVATE_KEY=<pem-value> sofie-bot
```

## Contributing

If you have suggestions for how sofie-bot could be improved, or want to report a bug, open an issue! We'd love all and any contributions.

For more, check out the [Contributing Guide](CONTRIBUTING.md).

## License

[ISC](LICENSE) © 2026 Johan Nyman
