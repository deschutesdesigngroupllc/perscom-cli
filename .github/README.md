<p align="center"><img src="../art/header.png" alt="Logo"></p>

<div align="center">

# The Official PERSCOM Command Line Tool

The PERSCOM Command Line Interface (CLI) tool offers a streamlined approach to interact with your PERSCOM data efficiently.

[![Deployment](https://github.com/DeschutesDesignGroupLLC/perscom-cli/actions/workflows/main.yml/badge.svg)](https://github.com/DeschutesDesignGroupLLC/perscom-cli/actions/workflows/main.yml)

[Documentation](https://docs.perscom.io)

</div>

## Introduction

The PERSCOM CLI provides a clean and elegant way to manage personnel through an intuitive and powerful command line tool.

```bash
perscom users:view 1
```

## Getting Started

To utilize the PERSCOM CLI, an active account at [https://perscom.io](https://perscom.io) is essential. You will also need your PERSCOM ID, found in the settings of your PERSCOM dashboard, and an API key.

### Installation

The CLI is distributed as a single executable PHP archive and requires PHP 8.1 or higher. Download the latest release and place it on your `PATH`:

```bash
curl -L -o perscom https://github.com/DeschutesDesignGroupLLC/perscom-cli/releases/latest/download/perscom
chmod +x perscom
sudo mv perscom /usr/local/bin/perscom
```

A Docker image is also published to the GitHub Container Registry:

```bash
docker run --rm \
  -e PERSCOM_ID=your-perscom-id \
  -e PERSCOM_API_KEY=your-api-key \
  ghcr.io/deschutesdesigngroupllc/perscom:latest users:view
```

### Configuration

Run the install command and enter your PERSCOM ID and API key when prompted:

```bash
perscom install
```

Your credentials are stored in `~/.perscom-cli/config.json`. If no configuration file exists, the CLI falls back to the `PERSCOM_ID` and `PERSCOM_API_KEY` environment variables. To remove the stored credentials, run:

```bash
perscom uninstall
```

## Usage

| Command                                 | Description                                  |
| --------------------------------------- | -------------------------------------------- |
| `perscom install`                       | Store your PERSCOM ID and API key            |
| `perscom uninstall`                     | Remove the stored credentials                |
| `perscom users:view [id]`               | List all users, or view a single user by ID  |
| `perscom users:create <name> <email>`   | Create a new user                            |
| `perscom users:update <id> --body=JSON` | Update a user with a JSON payload            |
| `perscom users:delete <id>`             | Delete a user                                |

Commands prompt for any missing required arguments. Results are displayed as a table. For example:

```bash
# List all users
perscom users:view

# Update a user's name
perscom users:update 1 --body='{"name": "Jane Doe"}'

# Delete a user
perscom users:delete 1
```

Run `perscom list` to see every available command, or `perscom help <command>` for a command's arguments and options.

## Documentation

Visit our documentation [here](https://docs.perscom.io) to get started.

## Contributing

Please see [here](../.github/CONTRIBUTING.md) for more details about contributing.

## License

The PERSCOM CLI is open-source software licensed under the [MIT License](../LICENSE.md).
