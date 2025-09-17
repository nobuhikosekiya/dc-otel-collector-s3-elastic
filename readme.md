# OpenTelemetry Collector with S3 & Elasticsearch

A custom OpenTelemetry Collector distribution that collects telemetry data (traces, metrics, and logs) and exports them to multiple destinations including AWS S3, Elasticsearch, and Elastic APM.

## Architecture

```
┌─────────────────┐    ┌──────────────────────┐    ┌─────────────────────┐
│   Data Sources  │    │  OpenTelemetry       │    │    Destinations     │
│                 │    │     Collector        │    │                     │
├─────────────────┤    ├──────────────────────┤    ├─────────────────────┤
│ • OTLP gRPC     │───▶│ Receivers:           │───▶│ • AWS S3 (logs,     │
│   :4317         │    │  - otlp              │    │   metrics, traces)  │
│ • OTLP HTTP     │    │  - filelog           │    │                     │
│   :4318         │    │  - hostmetrics       │    │ • Elasticsearch     │
│ • System Logs   │    │                      │    │   (ECS & OTel mode) │
│   /var/log/*.log│    │ Processors:          │    │                     │
│ • Host Metrics  │    │  - batch             │    │ • Elastic APM       │
│   (CPU, Memory, │    │  - memory_limiter    │    │                     │
│   Disk, Network)│    │  - resourcedetection │    │ • Debug Console     │
│                 │    │  - attributes        │    │                     │
└─────────────────┘    │  - resource          │    └─────────────────────┘
                       └──────────────────────┘
```

## Features

- **Multi-protocol ingestion**: OTLP gRPC and HTTP receivers
- **System monitoring**: Host metrics collection (CPU, memory, disk, network)
- **Log collection**: Platform log files from `/var/log/`
- **Multiple exporters**:
  - AWS S3 for data archival
  - Elasticsearch with ECS and OpenTelemetry mappings
  - Elastic APM for APM data
  - Debug exporter for troubleshooting
- **Resource detection**: Automatic host information gathering
- **Containerized deployment**: Docker and Docker Compose support

## Quick Start

### Prerequisites

- Docker and Docker Compose
- AWS credentials with S3 access
- Elasticsearch cluster (optional)
- Elastic APM server (optional)

### 1. Environment Configuration

Copy the example environment file and configure your settings:

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

```bash
# Elasticsearch (optional)
ELASTICSEARCH_URL=https://your-elasticsearch-cluster:443
ELASTICSEARCH_API_KEY=your-api-key

# AWS S3 (required for S3 export)
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_S3_BUCKET=your-telemetry-bucket
AWS_REGION=us-west-2

# Elastic APM (optional)
ELASTIC_APM_SERVER_ENDPOINT=https://your-apm-server:443
ELASTIC_APM_SECRET_TOKEN=your-secret-token
```

### 2. Build and Run

Using Docker Compose:
```bash
docker-compose up -d
```

Or build manually:
```bash
chmod +x docker.sh
./docker.sh
```

### 3. Test the Setup

Install Python dependencies and run the test script:
```bash
pip install -r requirements.txt
python test_trace.py
```

## Configuration Details

### Receivers

- **OTLP Receiver**: Accepts traces, metrics, and logs via gRPC (4317) and HTTP (4318)
- **File Log Receiver**: Monitors `/var/log/*.log` files
- **Host Metrics Receiver**: Collects system metrics every 30 seconds

### Processors

- **Batch Processor**: Batches telemetry data for efficient export
- **Memory Limiter**: Prevents memory overuse (2GB limit)
- **Resource Detection**: Adds host information to telemetry data
- **Attributes Processor**: Maps data stream attributes to ECS format
- **Resource Processor**: Removes sensitive process information

### Exporters

#### AWS S3
- Separate prefixes for different data types (`logs/`, `metrics/`, `traces/`)
- Configurable queue settings for reliability
- 20-second timeout for uploads

#### Elasticsearch
- **ECS Mode**: Data formatted according to Elastic Common Schema
- **OpenTelemetry Mode**: Native OpenTelemetry format
- Dynamic indexing based on data type

#### Elastic APM
- Direct integration with Elastic APM server
- Bearer token authentication

### Pipelines

1. **Host Metrics Pipeline**: `hostmetrics → processors → elasticsearch + s3`
2. **Platform Logs Pipeline**: `filelog → processors → elasticsearch + s3`
3. **Traces Pipeline**: `otlp → processors → apm + debug + s3`

## Development

### Custom Build Configuration

The collector is built using the OpenTelemetry Collector Builder with components defined in `builder-config.yaml`:

**Included Components:**
- **Exporters**: Debug, OTLP, AWS S3, Elasticsearch
- **Processors**: Batch, Resource Detection, Attributes, Resource, Memory Limiter
- **Receivers**: OTLP, File Log, Host Metrics
- **Providers**: Environment, File, HTTP/HTTPS, YAML

### Multi-Architecture Support

The build script supports both ARM64 and AMD64 architectures:
```bash
docker buildx build --platform=linux/amd64,linux/arm64 .
```

## Monitoring & Troubleshooting

### Health Checks

The collector exposes endpoints for monitoring:
- OTLP gRPC: `localhost:4317`
- OTLP HTTP: `localhost:4318`

### Debug Output

Enable debug logging by checking the console output:
```bash
docker-compose logs -f otel-collector
```

### Common Issues

1. **Permission Issues**: The container runs as root to access system metrics
2. **Memory Limits**: Adjust `limit_mib` in the memory_limiter processor if needed
3. **Network Connectivity**: Ensure AWS and Elasticsearch endpoints are reachable

## Security Considerations

- Store sensitive credentials in `.env` file (excluded from git)
- Use IAM roles instead of access keys when possible
- Enable TLS for production deployments
- Regularly rotate API keys and tokens

## Contributing

1. Fork the repository
2. Make your changes
3. Test with the provided test script
4. Submit a pull request

## License

This project is open source. Please refer to the license file for details.

## Support

For issues and questions:
- Check the OpenTelemetry Collector documentation
- Review container logs for error messages
- Ensure all environment variables are properly set