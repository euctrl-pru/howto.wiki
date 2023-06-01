# Accessing MinIO/Trino Infrastructure for OSN

This guide will walk you through setting up access to the new MinIO/Trino infrastructure for OSN.

## Getting Started

1. Let **Allan Tart** know that you want to be a beta tester for MinIO/Trino. Send the following email to tart@opensky-network.org:

2. Create an account at [OpenSky Network Auth](https://auth.opensky-network.org/auth/realms/opensky-network/account/) and inform Allan so he can grant you access.

## Install MinIO CLI

Install the MinIO Client (mc) based on your operating system:

- For Windows: [MinIO Client for Windows](https://min.io/docs/minio/windows/reference/minio-mc.html?ref=docs#install-mc). After installation, ensure the MinIO binary is in your PATH. Example path `C:\Users\<username>\dev\bin`.

- For Linux: Run the following commands:
  ```shell
  wget https://dl.min.io/client/mc/release/linux-amd64/mc
  chmod +x mc
  sudo mv mc /usr/local/bin/mc
  ```
For more info, see [4. (Optional) Install the MinIO Client](https://min.io/docs/minio/linux/index.html).

- For Mac: Run the following commands: 
  ```shell
  brew install minio/stable/mc
  ```
For more info, see [4. (Optional) Install the MinIO Client](https://min.io/docs/minio/macos/index.html).

Setup MinIO CLI
1. Define an Access Key (remember to store the values securely, e.g. in your password manager).
2. Define your mc alias:
  ```shell
  mc alias set opensky https://s3.opensky-network.org/ <ACCESS_KEY> <ACCESS_KEY_SECRET>
  ```

Use MinIO CLI
Use the mc command to access OSN data. Example command to list 10s state vector files:
  ```shell
  mc ls opensky/ec-datadump/2023-05-17/00
  ```

## Access Trino
Trino provides a SQL layer on top of the data.

1. Install the trino CLI from [Trino | Get started with Trino](https://trino.io/).
2. Download and save the JAR file to a preferred directory. In the ECTL windows laptop, use the dev folder. On a Mac you might use:
   ```shell
   mv ~/Downloads/trino-cli-418-executable.jar ~/.local/bin/
   mv trino-cli-418-executable.jar trino
   ```

3. Use the trino CLI to query the data:
   ```shell
   trino --external-authentication --user=espinielli --server=https://trino.opensky-network.org
   trino> use minio.osky;
   ```

Note: If you encounter a java.net.ConnectException: Failed to connect to trino.opensky-network.org/194.209.200.34:443 error, check your network settings and firewall rules.

Enjoy exploring data with MinIO and Trino!