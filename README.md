# Distributed Key-Value Store

A high-performance, distributed key-value store implementation built on top of BoltDB. This project demonstrates advanced distributed systems concepts including horizontal partitioning, data replication, and consistent hashing for shard distribution.

## Features

- **Horizontal Partitioning**: Automatic data distribution across multiple shards using consistent hashing
- **HTTP API**: RESTful endpoints for key-value operations
- **Embedded Storage**: Built on BoltDB for reliable, embedded key-value storage
- **Shard Management**: Configurable shard topology with automatic request routing
- **High Availability**: Support for multiple replicas and failover scenarios

## Architecture

The system uses a sharded architecture where:
- Keys are distributed across shards using consistent hashing
- Each shard runs as an independent process with its own BoltDB instance
- HTTP requests are automatically routed to the correct shard
- Configuration is managed through TOML files

## API Endpoints

### Retrieve Value
```bash
curl -Lkv 'http://localhost:8081/retrieve?key=mykey'
```

### Store Value
```bash
curl -Lkv 'http://localhost:8081/store?key=mykey&value=myvalue'
```

## Configuration

The system uses a TOML configuration file to define shard topology:

```toml
[[shards]]
name = "shard-1"
idx = 0
address = "localhost:8081"

[[shards]]
name = "shard-2"
idx = 1
address = "localhost:8082"
```

## Running the System

1. Build the project: `go build`
2. Start each shard with appropriate configuration
3. The system will automatically route requests to the correct shard

## Contributing

**Contributor**: Dheeraj Kumar Alla

This project serves as a practical implementation of distributed systems concepts and is designed for educational purposes.
