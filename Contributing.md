# Contributing to FlexonCLI 🤝

Thank you for your interest in contributing to FlexonCLI! This guide will help you get started with contributing to the project.

## Development Setup

### Prerequisites
- .NET 8.0 SDK
- Git
- Visual Studio 2022 or VS Code
- PowerShell or Bash

### Getting Started
```bash
# Clone the repository
git clone https://github.com/LoSkroefie/flexon-cli.git
cd flexon-cli

# Build the project
dotnet build

# Run tests
dotnet test
```

## Project Structure

```
flexon-cli/
├── FlexonCLI/              # Core CLI project
│   ├── AI/                 # AI-related components
│   ├── Commands/           # CLI commands
│   └── Utils/              # Utility classes
├── Examples/               # Language examples
│   ├── Python/
│   ├── Ruby/
│   ├── PHP/
│   └── Java/
├── Tests/                  # Test projects
│   ├── Unit/
│   └── Integration/
└── docs/                   # Documentation
```

## Coding Standards

### C# Guidelines
- Use C# latest features
- Follow Microsoft coding conventions
- Use meaningful names
- Write XML documentation

### Example
```csharp
/// <summary>
/// Encrypts data using the specified algorithm.
/// </summary>
/// <param name="data">Data to encrypt</param>
/// <param name="key">Encryption key</param>
/// <param name="algorithm">Encryption algorithm</param>
/// <returns>Encrypted data</returns>
public byte[] Encrypt(byte[] data, string key, EncryptionAlgorithm algorithm)
{
    // Implementation
}
```

## Testing

### Unit Tests
```csharp
[Fact]
public void Encrypt_ValidData_ReturnsEncryptedData()
{
    // Arrange
    var data = new byte[] { 1, 2, 3 };
    var key = "testKey";

    // Act
    var result = encryptor.Encrypt(data, key);

    // Assert
    Assert.NotNull(result);
    Assert.NotEqual(data, result);
}
```

### Integration Tests
```csharp
[Fact]
public async Task SerializeDeserialize_ComplexObject_PreservesData()
{
    // Test implementation
}
```

## Documentation

### Code Documentation
- XML comments for public APIs
- README updates for new features
- Wiki documentation for complex features

### Example Documentation
```csharp
/// <summary>
/// Represents a game state with player and world data.
/// </summary>
public class GameState
{
    /// <summary>
    /// Gets or sets the player's current position.
    /// </summary>
    public Vector3 Position { get; set; }
}
```

## Pull Request Process

1. **Fork and Clone**
```bash
git clone https://github.com/yourusername/flexon-cli.git
```

2. **Create Branch**
```bash
git checkout -b feature/your-feature-name
```

3. **Make Changes**
```bash
# Make your changes
git add .
git commit -m "feat: add new feature"
```

4. **Push Changes**
```bash
git push origin feature/your-feature-name
```

5. **Create Pull Request**
- Use the PR template
- Reference issues
- Add documentation

## Release Process

### Version Numbers
- Follow SemVer
- Update CHANGELOG.md
- Tag releases

### Example Version
```
1.2.3
│ │ │
│ │ └─ Patch: Bug fixes
│ └─── Minor: New features
└───── Major: Breaking changes
```

## Community Guidelines

### Communication
- Be respectful
- Stay professional
- Help others
- Share knowledge

### Issue Reports
```markdown
**Description**
Clear description of the issue

**Steps to Reproduce**
1. Step one
2. Step two
3. Step three

**Expected Behavior**
What should happen

**Actual Behavior**
What actually happens
```

## Development Workflow

### Feature Development
1. Create issue
2. Discuss approach
3. Implement feature
4. Write tests
5. Update docs
6. Submit PR

### Bug Fixes
1. Reproduce issue
2. Write test
3. Fix bug
4. Verify fix
5. Submit PR

## Best Practices

### Code Quality
- Write clean code
- Add comments
- Follow patterns
- Use SOLID principles

### Testing
- High coverage
- Clear test names
- Proper assertions
- Mock external dependencies

### Documentation
- Keep updated
- Be clear
- Add examples
- Include edge cases

## Additional Resources

### Documentation
- [Development Guide](Development-Guide)
- [API Reference](API-Reference)
- [Testing Guide](Testing-Guide)

### Tools
- Code analyzers
- Test frameworks
- Documentation generators

### Examples
- Code samples
- Test patterns
- Documentation templates
