# GDork — Google Dork Automation

A Python-based command-line utility for automating Google search operator queries during authorized security reconnaissance and security research.

GDork organizes predefined search queries into security-focused categories, supports custom query creation, and provides structured result exports for further analysis.

## Overview

Google dorking uses advanced search operators to identify publicly indexed resources and information.

GDork simplifies this process through an interactive CLI that allows security researchers to execute categorized search queries against a specified domain or conduct broader research.

The tool includes more than 80 predefined queries, configurable request delays, target-domain filtering, progress tracking, and JSON or TXT result exports.

## Features

- **Predefined query library:** 80+ Google dorks organized into security categories.
- **Custom query builder:** Create and execute custom search queries.
- **Domain targeting:** Automatically apply `site:` restrictions to queries.
- **Request management:** Configurable delays and randomized timing.
- **User-Agent rotation:** Rotate between predefined browser User-Agent strings.
- **Interactive CLI:** Terminal-based interface with progress indicators.
- **Selective execution:** Run an entire category or select individual queries.
- **Result export:** Save collected results in JSON or TXT format.
- **Ethical-use confirmation:** Requires user acknowledgement before execution.
- **Session management:** Supports multiple scans in one session.

## Search Categories

| Category | Queries | Purpose |
|---|---:|---|
| Exposed Files & Directories | 15 | Identify publicly indexed files and directory listings |
| Login Pages & Admin Panels | 15 | Locate indexed authentication interfaces |
| Sensitive Documents | 10 | Search for potentially exposed documents |
| Vulnerable Systems & Technologies | 15 | Identify technology-related exposure indicators |
| Network Devices & IoT | 15 | Search for publicly indexed infrastructure interfaces |
| Cloud & API Exposure | 10 | Identify potentially exposed cloud and API resources |
| Custom Dork Builder | Custom | Create user-defined search queries |

## Technology Stack

- **Language:** Python 3.8+
- **HTTP Requests:** Requests
- **HTML Parsing:** BeautifulSoup4
- **Terminal Interface:** Rich
- **Search Technique:** Google Search Operators
- **Output:** JSON, TXT

## Requirements

- Python 3.8 or higher
- pip
- Internet connectivity

## Installation

Clone the repository:

```bash
git clone https://github.com/miidhunraj/gdork.git
cd gdork
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Start GDork:

```bash
python gdork.py
```

### Execution workflow

1. Review and accept the ethical-use notice.
2. Enter an optional target domain.
3. Configure the request delay.
4. Specify the maximum number of results per query.
5. Select a search category.
6. Choose all queries or specific queries.
7. Review the collected results.
8. Export results as JSON or TXT.

## Example Search Operators

| Operator | Function |
|---|---|
| `site:` | Restricts results to a specific domain |
| `inurl:` | Searches for terms within URLs |
| `intitle:` | Searches page titles |
| `filetype:` | Filters results by file extension |
| `intext:` | Searches for terms within page content |
| `"..."` | Searches for an exact phrase |
| `OR` | Combines alternative search terms |
| `-term` | Excludes matching terms |

## Output Formats

GDork supports two export formats.

**JSON**

Structured output containing:
- Search query
- Query description
- Category
- Result URL
- Page title
- Search result snippet
- Timestamp

**TXT**

Human-readable output containing categorized search results and associated metadata.

## Project Structure

```text
gdork/
├── gdork.py
├── gdork_reference.html
├── requirements.txt
├── README.md
└── results/
    ├── gdork_results_*.json
    └── gdork_results_*.txt
```

## Security & Responsible Use

GDork is intended for:
- Authorized security assessments
- Controlled penetration testing
- CTF environments
- In-scope bug bounty research
- Educational security research

Only investigate systems and information within your authorization. Publicly indexed information is not necessarily authorized for access, collection, or use. Respect applicable laws, program scopes, and website terms.

Search results may be outdated or inaccurate. Independently validate findings before reporting them.

## Contributing

Contributions and improvements are welcome.

Potential areas for development include:
- Additional search categories
- Alternative search engine support
- Improved result processing
- Additional export formats
- Automated testing and documentation

To contribute, fork the repository, create a feature branch, and submit a pull request.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

## Developer

**Midhun Raj**

BCA Student | Cybersecurity | AI & Cloud Computing

- GitHub: [@miidhunraj](https://github.com/miidhunraj)
- Portfolio: [miidhunraj.live](https://miidhunraj.live)
- Email: miidhunraj@gmail.com
