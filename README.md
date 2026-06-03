# Shopify — Azure Static Website

A shopping website automatically deployed to **Azure Blob Storage** via **GitHub Actions CI/CD pipeline**

## Tech Stack
- HTML / CSS
- Azure Blob Storage (Static Website Hosting)
- GitHub Actions (CI/CD)

##  How it works
Every push to `main` triggers the GitHub Actions workflow which automatically uploads the latest files to Azure Blob Storage.

## 📁 Project Structure
shopify/
├── .github/
│   └── workflows/
│       └── deploy.yml   # CI/CD pipeline
├── src/
│   ├── index.html       # Main website
│   └── style.css        # Styles
└── README.md