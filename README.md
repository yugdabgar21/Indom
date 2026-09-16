<div align="center">

<img src="apps/frontend/public/logo.png" alt="Indom" width="140"/>

# INDOM.

### Built for applications, not conversations.
### Stop back-and-forth prompting. Start applying.

<p>
<a href="https://indomcv.me">🌐 Live App</a> •
<a href="https://instagram.com/getindom">📸 Instagram</a> •
<a href="https://github.com/yugdabgar21/Indom/issues">🐛 Report Bug</a> •
<a href="https://github.com/yugdabgar21/Indom/issues">✨ Request Feature</a> •
<a href="CONTRIBUTING.md">🤝 Contribute</a>
</p>

<p>
<img src="https://img.shields.io/badge/License-Apache_2.0-00ff87.svg"/>
<img src="https://img.shields.io/badge/Python-3.10+-00ff87.svg"/>
<img src="https://img.shields.io/badge/Next.js-16-00ff87.svg"/>
<img src="https://img.shields.io/badge/PRs-Welcome-00ff87.svg"/>
<img src="https://img.shields.io/badge/Open%20Source-Always-00ff87.svg"/>
</p>

</div>

---

## 🚀 Indom is now live

**Indom is live at [https://indomcv.me](https://indomcv.me).**

You can use the hosted application to tailor a resume to a specific job description without setting up the local project.

- **2 free credits**
- **No credit card required**
- **Failed runs do not consume credits**
- **15-day resume archive**
- **2 free regenerations**
- Privacy-focused workflow
- ATS-friendly PDF output

> The local open-source version remains available in this repository.

---

# What is Indom?

Indom is an AI-powered resume tailoring platform built specifically for job applications.

Instead of opening a general-purpose AI chatbot and repeatedly prompting it to:

1. Read your resume
2. Read the job description
3. Find missing skills
4. Rewrite relevant sections
5. Keep your real experience intact
6. Explain what changed
7. Generate a professional PDF
8. Tell you what to learn

Indom turns those steps into one application-focused workflow.

**Upload your CV. Paste the job description. Tailor. Review. Apply.**

---

# The Problem

Your generic resume is rarely written for one specific job.

A job posting may emphasize:

- Specific technologies
- Specific tools
- Specific skills
- Specific responsibilities
- Specific keywords
- Specific experience levels

Manually adapting your resume for every application takes time.

Using a general AI chatbot can reduce some of that work, but it still leaves you managing the workflow yourself.

You end up copying and pasting.

Then prompting again.

Then fixing something the AI changed.

Then asking it to preserve a project.

Then asking for a PDF.

Then asking what changed.

Then doing the same thing for the next job.

**Indom turns that repetitive process into a structured workflow.**

---

# Built for Applications, Not Conversations

Indom is not trying to be another general AI assistant.

It is purpose-built around one task:

> **Turn an existing CV + a specific job description into a job-focused application package.**

The goal is not to invent a better career.

The goal is to present the experience you already have in a way that is more relevant to the role.

---

# Core Workflow

```text
                    Master CV
                        │
                        ▼
                 Upload Your CV
                        │
                        ▼
              Paste Job Description
                        │
                        ▼
              Job Requirement Analysis
                        │
                        ▼
             Experience-Aware Tailoring
                        │
                        ▼
                Match / Gap Analysis
                        │
                        ▼
             Transparent AI Changes
                        │
                        ▼
               ATS-Friendly Resume
                        │
                        ▼
                  Learning Roadmap
                        │
                        ▼
                    Apply
```

---

# What Indom Does

| Feature | What it does |
|---|---|
| 🎯 Experience-Aware Tailoring | Adapts your resume according to the target role and your existing experience |
| 📊 Match Analysis | Compares your CV against the target job description |
| 🔍 Gap Analysis | Identifies missing or weakly represented requirements |
| ⚠️ Transparent AI Changes | Shows what the AI added or changed |
| 📝 ATS-Friendly PDF | Generates a clean, searchable PDF designed for ATS parsing |
| 📚 Learning Roadmap | Identifies technologies and skills worth learning before interviews |
| 🤖 Multi-Provider AI | Supports multiple AI providers |
| 🔎 Model Browser | Browse and select available models |
| 🔁 Smart Fallback | Attempts another compatible model when a provider/model fails |
| ⚡ Live Progress | Shows processing progress while the resume is being generated |
| 🔒 Local-First Mode | Run the open-source application locally |
| ⚙️ Browser Settings | Configure providers and models from the application |

---

# What Indom Does Not Do

Indom is designed to improve relevance without fabricating your career.

It does **not** intentionally invent:

- Companies
- Employment history
- Job titles
- Dates
- Projects
- Personal information
- Fake achievements

Instead, tailoring focuses on relevant information such as:

- Skills
- Keywords
- Professional summary
- Technologies
- Relevant experience
- ATS-oriented formatting

AI-generated additions are surfaced so you can review them before using the output.

**You remain responsible for reviewing the final resume before submitting an application.**

---

# Match Analysis

Indom compares your resume with the exact job description you provide.

The analysis can help identify:

- Matching skills
- Missing skills
- Important keywords
- Job requirements
- Areas where your resume is weakly aligned

The result gives you a clearer picture of how your current CV relates to the specific posting.

---

# Transparent AI Changes

AI should not silently rewrite your resume.

Indom is designed around visibility.

You can review:

- Added keywords
- Suggested skills
- Resume changes
- Match-score changes
- Learning recommendations

The objective is simple:

> **Know what changed before you apply.**

---

# ATS-Friendly PDF Generation

Indom generates resume PDFs using LaTeX.

This provides:

- Consistent document structure
- Searchable text
- Professional typography
- Predictable formatting
- Customizable templates
- Version-controlled source templates

LaTeX is not a guarantee that a resume will pass every ATS. ATS implementations vary between employers and vendors.

Indom focuses on producing clean, structured, machine-readable resumes.

---

# Learning Roadmap

Resume tailoring is only part of the application process.

If a target role mentions technologies or skills that are not strongly represented in your CV, Indom can generate a short learning roadmap.

The roadmap is designed to help you:

- Understand unfamiliar requirements
- Prioritize what to learn
- Prepare before interviews
- Find learning resources

When SearXNG is configured, Indom can use it to retrieve learning resources.

---

# AI Providers

Indom supports multiple AI providers so you are not locked into one model or service.

| Provider | Local | Notes |
|---|---:|---|
| OpenRouter | No | Access multiple models through one provider |
| OpenCode Zen | No | Model access through OpenCode Zen |
| Ollama | Yes | Run supported models locally |
| OpenAI | No | OpenAI models |
| Anthropic | No | Claude models |
| Gemini | No | Google Gemini models |

Provider availability, models, pricing, and free tiers can change independently of Indom.

---

# Smart Model Browser

You should not need to manually search documentation just to find a model name.

Indom can:

- Retrieve available models
- Display provider-specific models
- Search models
- Select a model from the application

This reduces manual configuration.

---

# Smart Fallback

AI providers can fail.

Models can become unavailable.

Free models can disappear.

When possible, Indom can retry with another compatible model rather than forcing you to restart the entire workflow.

---

# Live Application

## 🌐 Use Indom Online

**Live:** [https://indomcv.me](https://indomcv.me)

The hosted version is designed for users who want to use Indom without installing the complete local development environment.

Current hosted experience includes:

- Resume upload
- Job description analysis
- Match and gap analysis
- AI-assisted tailoring
- ATS-friendly PDF generation
- Resume archive
- Regeneration support
- Free starting credits

---

# Run Indom Locally

The repository contains the open-source local application.

This is useful if you want:

- Local development
- Full control over the source code
- Local AI through Ollama
- Custom resume templates
- Self-managed configuration
- Contributions and experimentation

---

# Quick Start

```bash
git clone https://github.com/yugdabgar21/Indom.git
cd Indom
npm install
```

### Terminal 1: Backend

```bash
cd apps/backend
uv sync
uv run python -m uvicorn app.main:app --reload --port 8000
```

### Terminal 2: Frontend

```bash
cd apps/frontend
npm run dev
```

Open:

```text
http://localhost:3000
```

Then:

1. Upload your Master CV.
2. Paste a job description.
3. Start the tailoring workflow.
4. Review the changes.
5. Export the generated resume.
6. Apply.

---

# System Requirements

| Requirement | Version |
|---|---|
| Python | 3.10+ |
| Node.js | 18+ |
| npm | Latest recommended |
| uv | Latest |
| LaTeX | MiKTeX / MacTeX / TeX Live |
| Docker | Optional |

### Supported Platforms

- Windows
- macOS
- Linux

---

# Installation

## 1. Install Node.js

Download the current LTS release from:

https://nodejs.org

Verify:

```bash
node --version
npm --version
```

---

## 2. Install uv

Indom uses `uv` for Python dependency management.

### Windows

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### macOS / Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Verify:

```bash
uv --version
```

If `uv` is not found, restart your terminal.

---

## 3. Install Python

```bash
uv python install 3.13
```

Verify:

```bash
uv python list
```

---

## 4. Install LaTeX

Indom uses LaTeX for PDF generation.

### Windows

Install MiKTeX:

https://miktex.org/download

After installation:

- Update packages
- Enable automatic package installation
- Restart MiKTeX

### macOS

```bash
brew install --cask mactex
```

Or:

https://www.tug.org/mactex/

### Ubuntu / Debian

```bash
sudo apt-get install texlive-latex-base texlive-latex-extra texlive-fonts-recommended
```

### Fedora

```bash
sudo dnf install texlive-latex texlive-collection-latexextra
```

### Arch

```bash
sudo pacman -S texlive-most
```

Verify:

```bash
pdflatex --version
```

---

# Optional: SearXNG

SearXNG is optional.

It can be used to retrieve learning resources for the learning roadmap.

Without SearXNG, the core resume tailoring workflow can still run.

Install Docker:

https://www.docker.com/products/docker-desktop

Verify:

```bash
docker --version
```

Start SearXNG:

```bash
docker run -d -p 8080:8080 searxng/searxng
```

---

# Browser Settings

Normal configuration can be handled from the Indom interface.

Open:

```text
Settings
```

Then:

1. Select your AI provider.
2. Enter the required API key.
3. Select a model.
4. Save the configuration.

You can also use a configuration file when working with the local application.

---

# Configuration

Configuration can be stored in:

```text
config.yaml
```

Example:

```yaml
model:
  type: openrouter
  model_name: your-model
  endpoint: https://openrouter.ai/api/v1

searxng:
  url: http://localhost:8080

template:
  default: templates/classic.tex
```

Do not commit private API keys to Git.

---

# Project Structure

```text
Indom/
│
├── apps/
│   ├── frontend/
│   └── backend/
│
├── templates/
│
├── searxng/
│
├── config.yaml
├── docker-compose.yml
├── .env.example
└── README.md
```

---

# Tech Stack

## Frontend

- Next.js 16
- React
- TypeScript
- Tailwind CSS

## Backend

- FastAPI
- Python
- LiteLLM
- uv

## AI

- OpenRouter
- Ollama
- OpenAI
- Anthropic
- Gemini
- OpenCode Zen

## Search

- SearXNG

## Document Generation

- LaTeX
- pdfLaTeX

---

# Privacy

A resume contains personal information.

It can contain:

- Contact details
- Education
- Employment history
- Projects
- Skills
- Career information

The local version of Indom is designed so your files can remain on your machine.

If you use a cloud AI provider, the relevant content must be sent to that provider for processing according to the provider's API and privacy policies.

If you use Ollama locally, AI processing can remain on your machine.

**Local-first does not mean that every configuration is automatically offline.**

You choose the provider and therefore control where AI processing occurs.

---

# Hosted Version and Local Version

Indom now has two ways to use the project.

| | Hosted | Local |
|---|---|---|
| URL | https://indomcv.me | Your machine |
| Setup | None | Required |
| Open source | Repository available | Full source |
| Local AI | No | Yes, with Ollama |
| Custom templates | Limited by hosted app | Yes |
| API provider choice | Application dependent | Full control |
| Development | No | Yes |
| Self-hosting | Not required | Supported by source |

---

# Why Indom Instead of a General AI Chatbot?

General AI assistants are useful for many tasks.

Indom focuses on a narrower workflow.

| General AI Chat | Indom |
|---|---|
| Conversation-based | Application workflow |
| Manual prompting | Guided workflow |
| Manual resume tailoring | Automated tailoring pipeline |
| General-purpose output | Job-focused output |
| PDF generation requires additional steps | Resume PDF is part of the workflow |
| No dedicated match workflow | Match and gap analysis |
| No built-in application roadmap | Learning roadmap |
| Model/provider depends on the assistant | Multiple configurable providers |

The difference is not that one model can write better text.

The difference is the workflow around the model.

---

# FAQ

## Does Indom invent my experience?

It is designed not to invent companies, projects, employment history, dates, or personal information.

AI-generated changes should still be reviewed before submitting a resume.

---

## Does my resume leave my computer?

It depends on how you configure Indom.

With a local AI provider such as Ollama, processing can remain local.

With a cloud provider, the relevant content is sent to that provider for processing.

---

## Can I use OpenAI?

Yes.

Indom also supports:

- OpenRouter
- Ollama
- Anthropic
- Gemini
- OpenCode Zen

Provider and model availability can change over time.

---

## Is Docker required?

No.

Docker is optional and is mainly useful for the SearXNG integration.

The core resume workflow can run without it.

---

## Can I use my own LaTeX template?

Yes.

Templates are stored in:

```text
templates/
```

You can modify an existing template or create your own.

---

## Is Indom free?

The open-source local project is available under the Apache License 2.0.

The hosted application at https://indomcv.me has its own usage limits and credit model.

Check the live application for current hosted pricing and limits.

---

## Does Indom guarantee ATS success?

No.

No tool can guarantee that a resume will pass every ATS or result in an interview.

Indom focuses on structured, searchable, ATS-friendly resume output and job-specific relevance.

---

# Roadmap

The original planned roadmap has been moved into the project history because Indom is now live.

The project is no longer presented as a list of features that are merely "coming next."

Future work will be tracked as new releases and GitHub issues.

Potential future areas include:

- Cover letter generation
- Additional resume templates
- Portfolio generation
- LinkedIn optimization
- OCR support
- Easier installation
- Docker improvements
- Plugin integrations
- Community templates
- Additional application workflows

These are areas for future development, not promises of a specific release date.

For current implementation status, check the repository issues and releases.

---

# Contributing

Indom is open source.

Contributions are welcome, including:

- Bug fixes
- Resume templates
- Prompt improvements
- Documentation
- Translations
- UI improvements
- Performance improvements
- Testing
- New integrations

Clone the repository:

```bash
git clone https://github.com/yugdabgar21/Indom.git
cd Indom
```

Create a branch:

```bash
git checkout -b feature/amazing-feature
```

Commit:

```bash
git commit -m "feat: add amazing feature"
```

Push:

```bash
git push origin feature/amazing-feature
```

Then open a Pull Request.

---

# Good First Contributions

- 🎨 Resume templates
- 🤖 Prompt improvements
- 🌍 Translations
- 📖 Documentation
- 🐛 Bug fixes
- 💅 UI improvements
- ⚡ Performance
- 🧪 Testing

---

# Troubleshooting

| Problem | Possible solution |
|---|---|
| `uv` not found | Restart your terminal after installation |
| `pdflatex` missing | Install MiKTeX, MacTeX, or TeX Live |
| OpenRouter authentication error | Verify your API key and provider configuration |
| Resume generation fails | Check provider status or switch models |
| SearXNG unavailable | Make sure Docker/SearXNG is running |
| MiKTeX package missing | Enable automatic package installation |

---

# Security

If you discover a security vulnerability, please do not publish sensitive details in a public issue.

Use the repository's available security reporting mechanism or contact the maintainer privately.

Never commit:

- API keys
- Passwords
- Tokens
- Private credentials
- Personal resume data
- Production secrets

---

# License

Indom is licensed under the **Apache License 2.0**.

You can:

- Use it
- Modify it
- Fork it
- Distribute it
- Build on it

See the `LICENSE` file for the complete license text.

---

# Support the Project

If Indom saves you time or helps you build something useful:

⭐ Star the repository.

🐛 Report bugs.

💡 Suggest features.

🤝 Contribute.

Open-source projects grow through people who use, test, improve, and share them.

---

<div align="center">

# INDOM.

### Built for applications, not conversations.

**The question isn't "Can AI write a resume?"**

**It's "How fast can you send the next application?"**

🌐 **Live:** https://indomcv.me

⭐ Star the repository  
🍴 Fork it  
🐛 Report bugs  
💡 Suggest features  
🤝 Contribute

---

**Job searching is hard enough.**

**Resume tailoring shouldn't be.**

</div>
