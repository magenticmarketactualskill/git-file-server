# Git File Server

A Git file server built with Ruby compiled to WebAssembly (WASM) and running on Node.js. This project provides a Git API and CLI administration interface for managing Git repositories.

## Features

- **Ruby WASM Integration**: Core application logic written in Ruby and compiled to WebAssembly
- **Node.js Runtime**: Runs on Node.js with full filesystem and networking capabilities
- **Git Operations**: Support for clone, commit, push, pull, and other Git operations
- **CLI Interface**: Powerful command-line interface for repository management
- **HTTP API**: RESTful API for programmatic access to Git operations
- **Testing**: Comprehensive RSpec and Cucumber test suites

## Architecture

The git-file-server uses a three-tiered architecture:

1. **Node.js Host Environment**: Handles HTTP requests, networking, and system-level operations
2. **Ruby WASM Module**: Contains the core application logic and API implementation
3. **wasm-git Module**: Provides Git functionality via libgit2 compiled to WebAssembly

```
┌─────────────────────────────────────────────────────────┐
│                    Client (Browser/CLI)                  │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────┐
│              Node.js Host Environment                    │
│  ┌───────────────────────────────────────────────────┐  │
│  │              HTTP Server (Express)                │  │
│  └───────────────────────────────────────────────────┘  │
│                         │                                │
│                         ▼                                │
│  ┌───────────────────────────────────────────────────┐  │
│  │           Ruby WASM Module (ruby.wasm)            │  │
│  │  - API Implementation                             │  │
│  │  - Business Logic                                 │  │
│  │  - CLI Command Handling                           │  │
│  └───────────────────────────────────────────────────┘  │
│                         │                                │
│           ┌─────────────┴─────────────┐                  │
│           ▼                           ▼                  │
│  ┌────────────────┐         ┌────────────────┐          │
│  │  wasm-git      │         │  Filesystem    │          │
│  │  (libgit2)     │         │  & Network     │          │
│  └────────────────┘         └────────────────┘          │
└─────────────────────────────────────────────────────────┘
```

## Installation

### Ruby Gem Installation

```bash
gem install git_file_server
```

### From Source

```bash
git clone https://github.com/example/git-file-server.git
cd git-file-server
bundle install
```

## Usage

### CLI Commands

#### Check Repository Status

```bash
git-file-server status [PATH]
git-file-server status --path /path/to/repo --format json
git-file-server status --format summary --verbose
```

Options:
- `--path` - Repository path (defaults to current directory)
- `--format` - Output format: `detailed`, `summary`, or `json`
- `--verbose` - Enable verbose output
- `--debug` - Enable debug output

#### Clone Repository

```bash
git-file-server clone --url https://github.com/user/repo.git
git-file-server clone --url https://github.com/user/repo.git --target my-repo
git-file-server clone --url git@github.com:user/repo.git --branch main --depth 1
```

Options:
- `--url` - Repository URL to clone (required)
- `--target` - Target directory for clone
- `--branch` - Branch to clone (default: main)
- `--depth` - Create shallow clone with specified depth

#### Commit Changes

```bash
git-file-server commit "Commit message"
git-file-server commit "Fix bug" --path /path/to/repo --all
git-file-server commit "Add feature" --author_name "John Doe" --author_email "john@example.com"
```

Options:
- `--path` - Repository path (defaults to current directory)
- `--author_name` - Author name
- `--author_email` - Author email
- `--all` - Stage all changes before commit

#### Start Server

```bash
git-file-server server
git-file-server server --port 8080 --host localhost
git-file-server server --repo_path /path/to/repos
```

Options:
- `--port` - Server port (default: 3000)
- `--host` - Server host (default: 0.0.0.0)
- `--repo_path` - Repository base path

#### Version Information

```bash
git-file-server version
```

### Node.js Integration

To run the server with Node.js and Ruby WASM integration:

```bash
cd examples
npm install
npm start
```

The server will start on `http://0.0.0.0:3000` with the following API endpoints:

- `GET /health` - Health check
- `GET /api/repos` - List repositories
- `GET /api/repos/:id` - Get repository details
- `POST /api/repos/clone` - Clone repository
- `POST /api/repos/:id/commit` - Commit changes
- `POST /api/repos/:id/push` - Push changes
- `POST /api/repos/:id/pull` - Pull changes

### API Examples

#### List Repositories

```bash
curl http://localhost:3000/api/repos
```

#### Get Repository Details

```bash
curl http://localhost:3000/api/repos/1
```

#### Clone Repository

```bash
curl -X POST http://localhost:3000/api/repos/clone \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://github.com/user/repo.git",
    "target": "my-repo",
    "branch": "main"
  }'
```

#### Commit Changes

```bash
curl -X POST http://localhost:3000/api/repos/1/commit \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Commit message",
    "author_name": "John Doe",
    "author_email": "john@example.com"
  }'
```

## Development

### Running Tests

```bash
# Run RSpec tests
bundle exec rspec

# Run Cucumber features
bundle exec cucumber

# Run all tests
bundle exec rake test_all
```

### Project Structure

```
git-file-server/
├── bin/
│   └── git-file-server          # Executable CLI entry point
├── lib/
│   └── git_file_server/
│       ├── cli.rb               # CLI interface (Thor)
│       ├── commands/            # CLI command implementations
│       │   ├── status.rb
│       │   ├── clone.rb
│       │   ├── commit.rb
│       │   └── server.rb
│       ├── models/              # Domain models
│       │   ├── repository.rb
│       │   └── commit.rb
│       └── version.rb
├── spec/                        # RSpec tests
│   ├── spec_helper.rb
│   └── models/
│       ├── repository_spec.rb
│       └── commit_spec.rb
├── examples/
│   ├── nodejs-server.mjs        # Node.js integration example
│   └── package.json
├── Gemfile
├── Rakefile
├── git_file_server.gemspec
└── README.md
```

## Requirements

- Ruby 3.3.6 or higher
- Node.js 18.0.0 or higher (for server mode)
- Bundler

## Dependencies

### Ruby Dependencies

- `thor` - CLI framework
- `json` - JSON parsing and generation

### Node.js Dependencies

- `@ruby/4.0-wasm-wasi` - Ruby WASM runtime
- `@ruby/wasm-wasi` - WASM/WASI integration
- `express` - HTTP server framework
- `isomorphic-git` - Pure JavaScript Git implementation
- `wasm-git` - libgit2 compiled to WebAssembly

## Limitations

This is a proof-of-concept implementation with the following limitations:

1. **Threading**: No support for concurrent operations due to WASI limitations
2. **Networking**: Limited networking capabilities in pure WASI environment
3. **Git Operations**: Some advanced Git operations may not be fully implemented
4. **Performance**: May be slower than native Git implementations for large repositories

## Future Enhancements

- Full Git operation support (push, pull, fetch, merge, rebase)
- Authentication and authorization
- Repository browsing interface
- Webhook support
- Git LFS support
- Performance optimizations
- Comprehensive error handling
- Production-ready server implementation

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- [ruby.wasm](https://github.com/ruby/ruby.wasm) - Ruby WebAssembly port
- [wasm-git](https://github.com/petersalomonsen/wasm-git) - Git for WebAssembly
- [isomorphic-git](https://isomorphic-git.org/) - Pure JavaScript Git implementation
- [git-template](https://github.com/magenticmarketactualskill/git-template) - CLI pattern inspiration

## Support

For issues, questions, or contributions, please visit the [GitHub repository](https://github.com/example/git-file-server).
