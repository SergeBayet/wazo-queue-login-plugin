# Wazo Queue Login Plugin

This plugin adds two feature codes to Wazo:

- `*55<queue_id>`: Login to a specific queue
- `*56<queue_id>`: Logout from a specific queue

Example:

```
*551
```

logs the current endpoint into queue 1.

## Installation

```bash
wazo-plugind-cli -c "install git https://github.com/SergeBayet/wazo-queue-login-plugin"
```

## License

GPL-3.0
