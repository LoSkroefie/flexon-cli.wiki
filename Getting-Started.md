# Getting Started with FlexonCLI 🚀

## Installation

### Prerequisites
- .NET 8.0 or higher
- Git (optional, for development)

### Installation Methods

1. **Using .NET Tool**
```bash
dotnet tool install -g flexon-cli
```

2. **Using Homebrew (macOS)**
```bash
brew install flexon-cli
```

3. **Using Chocolatey (Windows)**
```bash
choco install flexon-cli
```

4. **Manual Installation**
- Download the latest release from GitHub
- Extract to your preferred location
- Add to system PATH

## Basic Usage

### 1. Serialize JSON Data
```bash
flexon-cli serialize -i input.json -o output.flexon
```

### 2. Deserialize Flexon Data
```bash
flexon-cli deserialize -i input.flexon -o output.json
```

### 3. Package Multiple Files
```bash
flexon-cli serialize -i config.json -i image.png -o package.flexon
```

### 4. Use Encryption
```bash
flexon-cli serialize -i data.json -o secure.flexon -e myKey
```

### 5. Validate Against Schema
```bash
flexon-cli serialize -i data.json -o valid.flexon -s schema.json
```

## Quick Examples

### Basic Data Storage
```bash
# Store configuration
flexon-cli serialize -i config.json -o app_config.flexon

# Store with encryption
flexon-cli serialize -i config.json -o secure_config.flexon -e myKey

# Store multiple files
flexon-cli serialize -i config.json -i assets.png -o package.flexon
```

### AI Data Management
```bash
# Store AI prompts
flexon-cli serialize -i prompts.json -o ai_prompts.flexon -s prompt_schema.json

# Package training data
flexon-cli serialize -i training.json -i embeddings.bin -o ai_package.flexon
```

### Game State Management
```bash
# Save game state
flexon-cli serialize -i state.json -i screenshots.png -o save.flexon -e gameKey

# Load game state
flexon-cli deserialize -i save.flexon -o ./game_data -e gameKey
```

## Next Steps

- Explore [Command Reference](Command-Reference) for detailed command information
- Check [Examples](Examples) for more use cases
- Learn about [AI Features](AI-Features) for AI data management
- Read [Security Guide](Security-Guide) for best practices
