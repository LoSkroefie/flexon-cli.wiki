# FlexonCLI Command Reference 📚

## Core Commands

### serialize
Convert files to Flexon format

```bash
flexon-cli serialize [options]

Options:
  -i, --input     Input file(s) to process. Can be specified multiple times
  -o, --output    Output Flexon file
  -s, --schema    JSON schema file for validation
  -e, --encrypt   Encryption key and optional algorithm
  -b, --benchmark Run performance benchmarks

Examples:
  flexon-cli serialize -i input.json -o output.flexon
  flexon-cli serialize -i data.json -i image.png -o package.flexon
  flexon-cli serialize -i input.json -o secure.flexon -e myKey ChaCha20
```

### deserialize
Convert Flexon files back to original format

```bash
flexon-cli deserialize [options]

Options:
  -i, --input     Input Flexon file
  -o, --output    Output directory or file
  -e, --encrypt   Encryption key (if file is encrypted)
  -b, --benchmark Run performance benchmarks

Examples:
  flexon-cli deserialize -i package.flexon -o ./output_dir
  flexon-cli deserialize -i encrypted.flexon -o data.json -e myKey
```

### benchmark
Run performance tests

```bash
flexon-cli benchmark [options]

Options:
  -i, --input     Input file to benchmark
  -o, --output    Output file for benchmark results
  -e, --encrypt   Include encryption in benchmark
  -b, --benchmark Show detailed metrics

Metrics Reported:
  - Serialization time
  - Deserialization time
  - Compression ratio
  - Memory usage
  - Throughput (MB/s)

Examples:
  flexon-cli benchmark -i large_dataset.json -o benchmark.flexon -b
  flexon-cli benchmark -i data.json -o secure.flexon -e myKey -b
```

## Legacy Commands

### encode
Convert JSON to Flexon (legacy support)
```bash
flexon-cli encode <input> <output> [key] [algorithm]
```

### decode
Convert Flexon to JSON (legacy support)
```bash
flexon-cli decode <input> <output> [key]
```

### inspect
View contents of a Flexon file
```bash
flexon-cli inspect <input> [output]
```

### validate
Validate Flexon against schema
```bash
flexon-cli validate <input> <schema>
```

### encrypt
Encrypt an existing Flexon file
```bash
flexon-cli encrypt <input> <output> <key> [algorithm]

Supported Algorithms:
  - AES256 (default)
  - ChaCha20
  - TripleDES
```

### decrypt
Decrypt an encrypted Flexon file
```bash
flexon-cli decrypt <input> <output> <key>
```

## Common Options

### Encryption Algorithms
- **AES256** (default): Industry-standard symmetric encryption
- **ChaCha20**: High-performance modern encryption
- **TripleDES**: Legacy system compatibility

### Input/Output
- Single file operations
- Multiple file packaging
- Directory output for deserialization

### Schema Validation
- JSON Schema support
- Custom schema validation
- AI data schemas

### Benchmarking
- Performance metrics
- Compression ratios
- Encryption overhead

## Error Handling

Common error codes and their meanings:
- **E001**: File not found
- **E002**: Invalid encryption key
- **E003**: Schema validation failed
- **E004**: Unsupported file type
- **E005**: Insufficient permissions
