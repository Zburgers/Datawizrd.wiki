# Welcome to DataWizrd v2.0 Wiki 🧙‍♂️

<div align="center">

```
██████╗  █████╗ ████████╗ █████╗ ██╗    ██╗██╗███████╗██████╗ ██████╗ 
██╔══██╗██╔══██╗╚══██╔══╝██╔══██╗██║    ██║██║╚══███╔╝██╔══██╗██╔══██║
██║  ██║███████║   ██║   ███████║██║ █╗ ██║██║  ███╔╝ ██████╔╝██║  ██║
██║  ██║██╔══██║   ██║   ██╔══██║██║███╗██║██║ ███╔╝  ██╔══██╗██║  ██║
██████╔╝██║  ██║   ██║   ██║  ██║╚███╔███╔╝██║███████╗██║  ██║██████╔╝
╚═════╝ ╚═╝  ╚═╝   ╚═╝   ╚═╝  ╚═╝ ╚══╝╚══╝ ╚═╝╚══════╝╚═╝  ╚═╝╚═════╝ 
```

**An Intelligent Data Preprocessing & EDA Assistant**

![Version](https://img.shields.io/badge/Version-2.0-blue?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Beta-orange?style=for-the-badge) ![Python](https://img.shields.io/badge/Python-3.8+-green?style=for-the-badge)

</div>

---

## 📖 About DataWizrd

DataWizrd is a modern, intelligent data analysis tool designed to streamline the exploratory data analysis (EDA) process. Built with PyQt6, it provides a sleek, dark-themed desktop interface that makes data preprocessing and feature analysis intuitive and efficient.

### 🎯 **Who Is This For?**

- **Students** learning data science and machine learning
- **Researchers** performing exploratory data analysis  
- **Data Analysts** preprocessing datasets for modeling
- **Anyone** who wants to understand their data quickly and intuitively

---

## 🚀 **Quick Navigation**

| Section | Description |
|---------|-------------|
| **[Getting Started](Getting-Started)** | Installation, setup, and first run |
| **[User Guide](User-Guide)** | Complete walkthrough of all features |
| **[API Reference](API-Reference)** | Technical documentation for developers |
| **[Contributing](Contributing)** | How to contribute to the project |
| **[FAQ](FAQ)** | Common questions and troubleshooting |
| **[Roadmap](Roadmap)** | Future features and development plans |

---

## ⭐ **Key Features**

### 📊 **Data Analysis**
- **Smart CSV Loading** with automatic chunking for large files
- **Interactive Feature Importance** analysis using Random Forest
- **Dynamic Correlation Analysis** with intelligent fallbacks
- **Comprehensive Data Metrics** and quality assessment
- **Real-time Histograms** and distribution visualizations

### 🎨 **Modern User Experience**
- **Responsive Dark Theme** that adapts to any screen size
- **Scrollable Interface** for datasets with hundreds of features
- **Progress Indicators** for long-running operations
- **Tabbed Organization** for clean workflow management
- **Feature Cards** with visual importance rankings

### 🏗️ **Architecture**
DataWizrd follows a modular architecture:

```
Datawizrd/
├── main.py              # Application entry point
├── core/                # Data management logic
├── ui/                  # User interface components
│   ├── main_window.py   # Main application window
│   └── styles/          # Theme and styling
├── workers/             # Background processing
├── utils/               # Helper functions
└── requirements.txt     # Dependencies
```

---

## 🔧 **Current Status (v2.0)**

### ✅ **Implemented Features**

| Component | Status | Description |
|-----------|--------|-------------|
| 🗂️ **Dataset Tab** | ✅ Complete | Data preview with histograms |
| 📈 **Dashboard Tab** | ✅ Complete | Analysis overview with metrics |
| 🎯 **Feature Importance** | ✅ Complete | Random Forest-based analysis |
| 🎨 **Dark Theme UI** | ✅ Complete | Modern, responsive interface |
| 📁 **CSV Loading** | ✅ Complete | Smart file handling |

### 🔄 **In Development**

| Component | Status | Description |
|-----------|--------|-------------|
| 🧹 **Cleaning Assistant** | 🔄 In Progress | Automated data cleaning suggestions |
| 🔍 **Query Tab** | 🔄 In Progress | Natural language data queries |
| 📊 **Advanced Visualizations** | 🔄 Planned | Complex statistical charts |
| 🤖 **AI Integration** | 🔄 Planned | GPT/Claude/Gemini API integration |

---

## 📚 **Documentation Sections**

### For Users
- **[Installation Guide](Installation)** - Step-by-step setup instructions
- **[Basic Tutorial](Basic-Tutorial)** - Your first analysis with DataWizrd
- **[Feature Overview](Feature-Overview)** - Detailed feature documentation
- **[Tips & Tricks](Tips-and-Tricks)** - Best practices and workflows

### For Developers
- **[Development Setup](Development-Setup)** - Setting up the dev environment
- **[Code Architecture](Code-Architecture)** - Understanding the codebase
- **[API Documentation](API-Documentation)** - Function and class references
- **[Testing Guide](Testing-Guide)** - Running and writing tests

### For Contributors
- **[Contribution Guidelines](Contributing)** - How to contribute effectively
- **[Issue Templates](Issue-Templates)** - Reporting bugs and requesting features
- **[Pull Request Process](Pull-Request-Process)** - Submitting your changes

---

## 🎯 **Quick Start**

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Zburgers/Datawizrd.git
   cd Datawizrd
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run DataWizrd:**
   ```bash
   python main.py
   ```

4. **Load your data and start analyzing!**

---

## 🤝 **Community & Support**

- **🐛 Found a bug?** [Open an issue](https://github.com/Zburgers/Datawizrd/issues/new)
- **💡 Have a feature request?** [Start a discussion](https://github.com/Zburgers/Datawizrd/discussions)
- **❓ Need help?** Check our [FAQ](FAQ) or [ask a question](https://github.com/Zburgers/Datawizrd/discussions/categories/q-a)

---

## 📈 **Version History**

| Version | Release Date | Key Features |
|---------|--------------|--------------|
| **v2.0** | August 2025 | Modern PyQt6 UI, Feature Importance, Dark Theme |
| **v1.x** | Previous | Legacy implementation |

---

## 🏆 **What Makes DataWizrd Special?**

1. **🎨 Beautiful Interface** - Modern dark theme with responsive design
2. **🧠 Intelligent Analysis** - Automated feature importance and correlation analysis
3. **⚡ Performance** - Efficient handling of large datasets with chunking
4. **🔧 Extensible** - Modular architecture for easy feature additions
5. **📱 Responsive** - Works across different screen sizes and resolutions

---

<div align="center">

**Ready to transform your data analysis workflow?**

**[⚡ Get Started Now](Getting-Started)** | **[📖 Read the Docs](User-Guide)** | **[🤝 Contribute](Contributing)**

---

*Built with ❤️ using PyQt6, pandas, and scikit-learn*

**[📚 Documentation](https://github.com/Zburgers/Datawizrd/wiki)** • **[🐛 Report Bug](https://github.com/Zburgers/Datawizrd/issues)** • **[💡 Request Feature](https://github.com/Zburgers/Datawizrd/discussions)**

</div>