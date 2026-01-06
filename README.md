# Environment Variable Detector

A smart environment variable detection script that scans source code and automatically generates `.env.example` files.

## Features

- Automatic detection of environment variables in source code
- Multi-language support (JavaScript, TypeScript, Python, Java, PHP, Go, Ruby)
- Framework detection (Next.js, React, Express, Vue, etc.)
- Security-focused identification of sensitive variables
- Detailed reporting showing variable sources
- No configuration needed

## Supported Project Types

- Next.js
- React (Create React App, Vite)
- Vue.js
- Express.js
- Node.js
- Python (Django, Flask)
- Java (Spring)
- PHP (Laravel, Symfony)
- Go
- Ruby on Rails
- Docker-based projects

## Installation

### Option 1: Direct download
```bash
curl -o env-detector.sh https://raw.githubusercontent.com/FaeizHamdard22/env-detector/main/env-detector.sh
chmod +x env-detector.sh
```

### Option 2: Clone repository
```bash
git clone git@github.com:FaeizHamdard22/env-detector.git
cd env-detector
chmod +x env-detector.sh
```

### Option 3: System-wide installation
```bash
sudo cp env-detector.sh /usr/local/bin/env-detector
sudo chmod +x /usr/local/bin/env-detector
```

## Usage

### Basic usage
```bash
# Run from project directory
env-detector .

# Or specify path
env-detector /path/to/your/project
```

### Examples

**Scan backend project:**
```bash
cd ~/my-backend
env-detector .
```

**Scan frontend project:**
```bash
cd ~/my-frontend
env-detector .
```

**Scan specific directory:**
```bash
env-detector ~/projects/my-app
```

## Output

The script creates:
1. Console output showing detected variables by file
2. `.env.example` file with template values
3. Summary statistics

### Sample output:
```
Environment Variable Detector
===================================

Directory: /home/user/my-project
Project Type: Express.js

Scanning for environment variables...
Found 6 unique environment variables

Variables by file:
src/app.ts
  - DATABASE_URL
  - JWT_SECRET
  - PORT

src/db.ts
  - DB_HOST
  - DB_PASSWORD
  - DB_USER

Creating .env.example file...
Created: /home/user/my-project/.env.example

Summary:
  - Unique variables: 6
  - Files scanned: 2
  - .env.example created successfully
```

## Generated .env.example File

The script creates a `.env.example` file with:

```env
# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_username
DB_PASSWORD=your_password_here
DB_NAME=your_database

# Security
JWT_SECRET=your_strong_secret_here

# Application
PORT=3000
NODE_ENV=development

# Instructions for use...
```

## How It Works

1. **Project Detection**: Analyzes project structure and configuration files
2. **Source Scanning**: Searches source files for environment variable patterns
3. **Variable Extraction**: Identifies unique environment variables
4. **Categorization**: Groups variables by type (database, security, API, etc.)
5. **Template Generation**: Creates `.env.example` with appropriate placeholder values

## Detection Patterns

The script detects environment variables in:

- JavaScript/TypeScript: `process.env.VARIABLE_NAME`, `REACT_APP_*`, `NEXT_PUBLIC_*`
- Python: `os.getenv("VARIABLE_NAME")`, `os.environ["VARIABLE_NAME"]`
- Java: `System.getenv("VARIABLE_NAME")`
- PHP: `getenv("VARIABLE_NAME")`, `$_ENV["VARIABLE_NAME"]`
- Go: `os.Getenv("VARIABLE_NAME")`
- Docker: `ENV VARIABLE_NAME`
- Environment files: `.env`, `.env.local`, etc.

## Best Practices

1. **Always review** the generated `.env.example` file
2. **Update sensitive values** before using in production
3. **Add to .gitignore**: Never commit actual `.env` files
4. **Use different files** for different environments:
   - `.env.local` for development
   - `.env.production` for production
   - `.env.staging` for staging

## Common Use Cases

- **New team members**: Quickly understand required environment variables
- **Project documentation**: Maintain up-to-date environment requirements
- **CI/CD pipelines**: Ensure all required variables are defined
- **Docker deployments**: Verify environment configuration
- **Multi-environment setups**: Manage different configuration sets

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

MIT License - see LICENSE file for details


## Author

Faeiz-Hamdrad 
GitHub: [FaeizHamdard22](https://github.com/FaeizHamdard22)

---

**Note**: This tool helps identify environment variables but does not guarantee completeness. Always verify with project documentation and team members.
```
