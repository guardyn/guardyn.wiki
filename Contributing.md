# Contributing to Guardyn

Thank you for your interest in contributing to Guardyn! This guide will help you get started.

## Code of Conduct

Please read and follow our [Code of Conduct](https://github.com/guardyn/guardyn/blob/main/CODE_OF_CONDUCT.md).

## Getting Started

1. Fork the repository
2. Clone your fork
3. Set up the development environment (see [Getting Started](Getting-Started))
4. Create a feature branch

```bash
git clone https://github.com/YOUR_USERNAME/guardyn.git
cd guardyn
nix develop
git checkout -b feature/your-feature-name
```

## Development Workflow

### Branch Naming

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `test/` - Test additions/improvements

### Commit Messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add user profile editing
fix: resolve message delivery race condition
docs: update API reference for media endpoints
refactor: simplify presence service logic
test: add integration tests for auth flow
```

### Pull Request Process

1. Ensure all tests pass: `just test`
2. Run linters: `just lint`
3. Update documentation if needed
4. Fill out the PR template
5. Request review from maintainers

## Code Standards

### Rust (Backend)

- Format with `rustfmt`: `cargo fmt`
- Lint with `clippy`: `cargo clippy`
- All public APIs must be documented
- Write tests for new functionality

```rust
/// Sends an encrypted message to the specified recipient.
///
/// # Arguments
/// * `recipient_id` - The unique identifier of the recipient
/// * `ciphertext` - The encrypted message payload
///
/// # Returns
/// The message ID and timestamp on success
///
/// # Errors
/// Returns an error if the recipient is not found or rate limited
pub async fn send_message(
    &self,
    recipient_id: &str,
    ciphertext: &[u8],
) -> Result<MessageResponse, Error> {
    // Implementation
}
```

### Dart/Flutter (Client)

- Format with `dart format`
- Analyze with `flutter analyze`
- Follow [Effective Dart](https://dart.dev/guides/language/effective-dart)

### Protocol Buffers

- Messages: `PascalCase`
- Fields: `snake_case`
- Enums: `SCREAMING_SNAKE_CASE` for values

```protobuf
message UserProfile {
  string user_id = 1;
  string display_name = 2;
}

enum AccountStatus {
  UNKNOWN = 0;
  ACTIVE = 1;
  SUSPENDED = 2;
}
```

## Testing

### Running Tests

```bash
# All tests
just test

# Backend only
cd backend && cargo test

# Client only
cd client && flutter test

# E2E tests
cd backend/crates/e2e-tests && cargo test

# With coverage
just test-coverage
```

### Writing Tests

- Unit tests for individual functions
- Integration tests for service interactions
- E2E tests for full user flows

## Documentation

### Writing Docs

- Use English for all documentation
- Update Wiki pages for user-facing changes
- Update `docs/` for technical documentation
- Include code examples where helpful

### API Documentation

- Document all public APIs
- Include request/response examples
- Note rate limits and error codes

## Security Contributions

### Reporting Vulnerabilities

**Do NOT open public issues for security vulnerabilities!**

See [SECURITY.md](https://github.com/guardyn/guardyn/blob/main/SECURITY.md) for responsible disclosure.

### Security Reviews

- All crypto-related changes require extra review
- Follow existing patterns in `backend/crates/crypto/`
- Reference standards (RFC, NIST) where applicable

## Areas for Contribution

### Good First Issues

Look for issues labeled [`good first issue`](https://github.com/guardyn/guardyn/labels/good%20first%20issue).

### Help Wanted

More challenging issues are labeled [`help wanted`](https://github.com/guardyn/guardyn/labels/help%20wanted).

### Current Priorities

1. **Voice/Video Calls**: SFrame implementation
2. **Client Improvements**: UI/UX enhancements
3. **Documentation**: Tutorials and guides
4. **Testing**: Increase test coverage
5. **Accessibility**: Screen reader support

## Community

- [GitHub Discussions](https://github.com/guardyn/guardyn/discussions) - Questions and ideas
- [Issues](https://github.com/guardyn/guardyn/issues) - Bug reports and feature requests

## Recognition

Contributors are recognized in:
- Release notes
- [CONTRIBUTORS.md](https://github.com/guardyn/guardyn/blob/main/CONTRIBUTORS.md)
- Project documentation

## License

By contributing, you agree that your contributions will be licensed under the project's license.

## Questions?

- Open a [Discussion](https://github.com/guardyn/guardyn/discussions)
- Check existing [Issues](https://github.com/guardyn/guardyn/issues)
- Review the [FAQ](FAQ)

Thank you for contributing to Guardyn! 🛡️
