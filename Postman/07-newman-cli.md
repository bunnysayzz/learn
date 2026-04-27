# Postman Newman (CLI)

## What is Newman?

Newman is Postman's command-line Collection Runner. It allows you to:
- Run Postman collections from command line
- Integrate with CI/CD pipelines
- Automate API testing
- Generate test reports
- Run tests headlessly (without UI)

## Installation

### Install via npm
```bash
npm install -g newman
```

### Verify Installation
```bash
newman --version
```

### Install with Reporters
```bash
npm install -g newman-reporter-html
npm install -g newman-reporter-junit
npm install -g newman-reporter-allure
```

## Basic Usage

### Run a Collection
```bash
newman run my_collection.json
```

### Run with Environment
```bash
newman run my_collection.json -e my_environment.json
```

### Run with Globals
```bash
newman run my_collection.json -g my_globals.json
```

### Run with Data File
```bash
newman run my_collection.json -d test_data.csv
```

## Command Line Options

### Essential Options

**Run Collection**
```bash
newman run <collection-file>
```

**Environment**
```bash
-e <environment-file>
--environment <environment-file>
```

**Globals**
```bash
-g <globals-file>
--globals <globals-file>
```

**Data File**
```bash
-d <data-file>
--iteration-data <data-file>
```

**Folder**
```bash
--folder <folder-name>
```

**Iteration Count**
```bash
-n <number>
--iteration-count <number>
```

**Delay**
```bash
--delay <milliseconds>
```

**Timeout**
```bash
--timeout-request <milliseconds>
--timeout-script <milliseconds>
```

**Verbose Output**
```bash
-v
--verbose
```

**Color Output**
```bash
--color on|off
```

**Bail on Failure**
```bash
--bail
```

**Suppress Exit Code**
```bash
--suppress-exit-code
```

### Examples

**Basic Run**
```bash
newman run collection.json
```

**With Environment and Globals**
```bash
newman run collection.json -e environment.json -g globals.json
```

**With Data File (CSV/JSON)**
```bash
newman run collection.json -d test_data.csv
```

**Run Specific Folder**
```bash
newman run collection.json --folder "Authentication"
```

**Multiple Iterations**
```bash
newman run collection.json -n 5
```

**With Delay Between Requests**
```bash
newman run collection.json --delay 1000
```

**Verbose Output**
```bash
newman run collection.json -v
```

**Stop on First Failure**
```bash
newman run collection.json --bail
```

## Exporting Collections

### Export from Postman
1. Open collection in Postman
2. Click "..." (three dots)
3. Select "Export"
4. Choose "Collection v2.1"
5. Save as JSON file

### Export Environment
1. Click "Environments" in sidebar
2. Click "..." next to environment
3. Select "Export"
4. Save as JSON file

## Data Files

### CSV Format
```csv
username,password,email
user1,pass123,user1@test.com
user2,pass456,user2@test.com
user3,pass789,user3@test.com
```

### JSON Format
```json
[
  {
    "username": "user1",
    "password": "pass123",
    "email": "user1@test.com"
  },
  {
    "username": "user2",
    "password": "pass456",
    "email": "user2@test.com"
  }
]
```

### Using Data in Requests
Reference data variables with double braces:
```
{{username}}
{{password}}
{{email}}
```

## Reporters

### Built-in Reporters

**CLI Reporter (Default)**
```bash
newman run collection.json
```

**JSON Reporter**
```bash
newman run collection.json -r json
newman run collection.json -r json --reporter-json-export results.json
```

**JUnit Reporter**
```bash
newman run collection.json -r junit
newman run collection.json -r junit --reporter-junit-export results.xml
```

### External Reporters

**HTML Reporter**
```bash
npm install -g newman-reporter-html
newman run collection.json -r html
newman run collection.json -r html --reporter-html-export results.html
```

**Allure Reporter**
```bash
npm install -g newman-reporter-allure
newman run collection.json -r allure
```

**TeamCity Reporter**
```bash
npm install -g newman-reporter-teamcity
newman run collection.json -r teamcity
```

### Multiple Reporters
```bash
newman run collection.json -r cli,json,html --reporter-html-export results.html
```

## CI/CD Integration

### GitHub Actions

**.github/workflows/postman-tests.yml**
```yaml
name: Postman Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Install Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      - name: Install Newman
        run: npm install -g newman newman-reporter-html
      - name: Run Postman Tests
        run: newman run collection.json -e environment.json -r html --reporter-html-export results.html
      - name: Upload Results
        uses: actions/upload-artifact@v2
        with:
          name: test-results
          path: results.html
```

### Jenkins

**Jenkinsfile**
```groovy
pipeline {
  agent any
  stages {
    stage('Install Newman') {
      steps {
        sh 'npm install -g newman newman-reporter-html'
      }
    }
    stage('Run Tests') {
      steps {
        sh 'newman run collection.json -e environment.json -r html --reporter-html-export results.html'
      }
    }
    stage('Publish Results') {
      steps {
        publishHTML(target: [
          reportDir: '.',
          reportFiles: 'results.html',
          reportName: 'Postman Test Results'
        ])
      }
    }
  }
}
```

### GitLab CI

**.gitlab-ci.yml**
```yaml
postman_tests:
  image: node:16
  script:
    - npm install -g newman newman-reporter-html
    - newman run collection.json -e environment.json -r html --reporter-html-export results.html
  artifacts:
    paths:
      - results.html
    when: always
```

### Travis CI

**.travis.yml**
```yaml
language: node_js
node_js:
  - '16'
install:
  - npm install -g newman newman-reporter-html
script:
  - newman run collection.json -e environment.json -r html --reporter-html-export results.html
```

## Advanced Usage

### Run from URL
```bash
newman run https://api.getpostman.com/collections/<collection-id>
```

### SSL Options
```bash
newman run collection.json --ssl-client-cert <cert-file> --ssl-client-key <key-file>
```

### Ignore SSL Errors
```bash
newman run collection.json --ignore-redirects
```

### Proxy Configuration
```bash
newman run collection.json --proxy <proxy-url>
```

### Custom Options File
Create `newman.config.json`:
```json
{
  "run": {
    "delay": 1000,
    "iterationCount": 5
  },
  "reporters": {
    "cli": {
      "silent": false
    },
    "html": {
      "export": "./results.html"
    }
  }
}
```

Run with config:
```bash
newman run collection.json -c newman.config.json
```

## Exit Codes

### Exit Code Meanings
- `0` - All tests passed
- `1` - Tests failed or error occurred

### Suppress Exit Code
```bash
newman run collection.json --suppress-exit-code
```

### Use in Scripts
```bash
newman run collection.json
if [ $? -eq 0 ]; then
  echo "Tests passed"
else
  echo "Tests failed"
  exit 1
fi
```

## Best Practices

### Collection Organization
- Keep collections focused and modular
- Use folders for logical grouping
- Add meaningful descriptions
- Include example responses

### Environment Management
- Use separate environments for each stage
- Never commit sensitive data
- Use environment variables for secrets
- Document required variables

### Test Design
- Write clear, focused tests
- Use descriptive test names
- Test both success and failure cases
- Keep tests independent

### CI/CD Integration
- Run tests on every commit
- Use appropriate reporters for your CI tool
- Archive test results
- Set up notifications for failures

### Performance
- Use delays to avoid rate limiting
- Run tests in parallel when possible
- Optimize test data size
- Monitor execution time

## Practice Exercise

1. Export your Postman collection as JSON
2. Export your environment as JSON
3. Run the collection with Newman:
   ```bash
   newman run collection.json -e environment.json
   ```
4. Run with HTML reporter:
   ```bash
   newman run collection.json -e environment.json -r html --reporter-html-export results.html
   ```
5. Create a CSV data file with test data
6. Run with data file:
   ```bash
   newman run collection.json -d test_data.csv
   ```

## Tips

- Use `--bail` to stop on first failure during development
- Use HTML reporter for detailed reports
- Use JUnit reporter for CI/CD integration
- Keep collection files in version control
- Use environment files for configuration
- Test locally before CI integration
- Monitor execution time for large collections

---
*Last updated: April 2026*
