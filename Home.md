# dataprof Wiki

Welcome to the DataProf wiki! This is your comprehensive guide to using DataProf for fast, efficient data profiling, ML readiness assessment, and **automated code generation**.

## 🌟 What's New in v0.4.6

**🐍 Revolutionary Code Snippet Generation** - DataProf now generates ready-to-use Python code for every ML recommendation!

- **Actionable Code Snippets**: Get immediate implementation code for preprocessing steps
- **Framework-Specific**: pandas, scikit-learn, and more with proper imports
- **Complete Script Generation**: Generate entire preprocessing pipelines with `--output-script`
- **Context-Aware**: Code is tailored to your specific data characteristics

Transform from *"Your data has missing values"* to *"Here's the exact code to fix it: `df['age'].fillna(df['age'].median(), inplace=True)`"*

## 🚀 Quick Links

- **[Main Repository](https://github.com/AndreaBozzo/dataprof)** - Source code and releases
- **[Issues](https://github.com/AndreaBozzo/dataprof/issues)** - Bug reports and feature requests
- **[Releases](https://github.com/AndreaBozzo/dataprof/releases)** - Download latest version

## 📚 Documentation Pages

### Getting Started
- **[Database Connectors](Database-Connectors)** - Direct database profiling for PostgreSQL, MySQL, SQLite, and DuckDB
- **[CLI Guide](CLI-Usage-Guide)** - General usage guide to dataprof CLI commands and functionalities

### Python Usage & ML Features
- **[Python API Reference](API-References)** - Complete reference for all DataProf Python functions and classes, including new v0.4.6 code snippet APIs.
- **[ML Features Guide](ML-Features)** - 🆕 **Enhanced with code snippets!** Complete guide to ML readiness assessment and automated preprocessing code generation.
- **[Ecosystem Integrations](Integrations)** - Complete guide to integrating DataProf with popular data science and ML tools.

### Advanced Features
- **[Apache Arrow Integration](Apache-Arrow-Integration)** - High-performance columnar processing with 20x memory efficiency for large datasets
- **[Performance Guide](Performance-Guide)** - Comprehensive performance analysis, benchmarks, and optimization tips
- **[Benchmarking](dataprof-Benchmarking-System)** - Newly dataprof benchmarking system explained and planned features

## 📖 Development & Contribution

### Development Setup
- **[Development Workflow](DEVELOPMENT)** - Branch strategy, development workflow, and release process
- **[IDE Setup Guide](IDE-Setup)** - Complete setup for VS Code, Rust, and Python development
- **[DevContainer Setup](DevContainer-Setup)** - Containerized development environment with databases
- **[Testing Guide](Testing-Guide)** - Comprehensive testing strategy and guidelines
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### Contribution Guidelines
- **[Contributing Guide](Contributing-Guide)** - How to contribute to the project
- **[Code of Conduct](Code-of-Conduct)** - Community guidelines and expectations
- **[Security Policy](Security-Policy)** - Security reporting and procedures

## 🎯 Quick Examples (v0.4.6)

### Get Actionable Code Snippets
```python
import dataprof

# Get ML readiness with code snippets
ml_score = dataprof.ml_readiness_score("data.csv")

for rec in ml_score.recommendations:
    if rec.code_snippet:
        print(f"📋 {rec.category}: {rec.description}")
        print(f"💻 Code: {rec.code_snippet}")
```

### Generate Complete Preprocessing Script
```bash
# Generate full preprocessing pipeline
dataprof data.csv --ml-score --output-script preprocess.py
```

## 📖 Additional Resources

For more information, check out the main repository documentation:
- `README.md` - Project overview and basic usage
- `CHANGELOG.md` - Version history and **v0.4.6 code snippet features**
- **[Archive](Archive)** - Historical documentation and roadmaps
