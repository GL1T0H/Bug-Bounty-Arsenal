# 🔍 Recon & Enumeration Tools

Subdomain enumeration, asset discovery, and passive/active reconnaissance tools.

## Subdomain Enumeration

| Tool | Description | Link |
|------|-------------|------|
| **3klector** | Asset collection from multiple sources | [GitHub](https://github.com/eslam3kl/3klector) |
| **crtfinder** | Fast tool to find subdomains via crt.sh | [GitHub](https://github.com/eslam3kl/crtfinder) |
| **Subfinder** | Fast passive subdomain enumeration | [GitHub](https://github.com/projectdiscovery/subfinder) |
| **Assetfinder** | Find domains & subdomains related to a target | [GitHub](https://github.com/tomnomnom/assetfinder) |
| **Altdns** | Subdomain discovery through alterations and mutations | [GitHub](https://github.com/infosec-au/altdns) |

## Directory & Path Discovery

| Tool | Description | Link |
|------|-------------|------|
| **Dirsearch** | Web path scanner | [GitHub](https://github.com/maurosoria/dirsearch) |

## HTTP Probing

| Tool | Description | Link |
|------|-------------|------|
| **Httpx** | Fast multi-purpose HTTP toolkit | [GitHub](https://github.com/projectdiscovery/httpx) |

## URL Discovery

| Tool | Description | Link |
|------|-------------|------|
| **Waybackurls** | Fetch known URLs from Wayback Machine | [GitHub](https://github.com/tomnomnom/waybackurls) |
| **Gau** | Fetch known URLs from AlienVault, Wayback, Common Crawl | [GitHub](https://github.com/lc/gau) |

## Filtering & Pattern Matching

| Tool | Description | Link |
|------|-------------|------|
| **Gf** | A wrapper around grep for common patterns | [GitHub](https://github.com/tomnomnom/gf) |
| **Gf-Patterns** | Community-contributed gf patterns | [GitHub](https://github.com/1ndianl33t/Gf-Patterns) |

## Secrets & Code

| Tool | Description | Link |
|------|-------------|------|
| **Git-hound** | Git secret scanner | [GitHub](https://github.com/tillson/git-hound) |
| **JSLUICE** | Extract URLs, paths & secrets from JS files | [Watch](https://www.youtube.com/watch?v=BnQBp83YbqY) |

## Scanning & Automation

| Tool | Description | Link |
|------|-------------|------|
| **Nuclei** | Fast vulnerability scanner based on templates | [GitHub](https://github.com/projectdiscovery/nuclei) |
| **Nuclei-Templates** | Community nuclei templates | [GitHub](https://github.com/projectdiscovery/nuclei-templates) |
| **Subjack** | Subdomain takeover tool | [GitHub](https://github.com/haccer/subjack) |

## Notifications

| Tool | Description | Link |
|------|-------------|------|
| **Notify** | Send scan output to Slack/Telegram/Discord | [Watch](https://www.youtube.com/watch?v=wP3n1JnqtMU) |

## Typical Recon Workflow

```bash
# 1. Subdomain Enumeration
subfinder -d target.com -o subs.txt
assetfinder --subs-only target.com >> subs.txt
sort -u subs.txt -o subs.txt

# 2. DNS Resolution & HTTP Probing
cat subs.txt | httpx -silent -o live_hosts.txt

# 3. URL Collection
cat live_hosts.txt | waybackurls > urls.txt
cat live_hosts.txt | gau >> urls.txt
sort -u urls.txt -o urls.txt

# 4. Pattern Matching
cat urls.txt | gf sqli > sqli_candidates.txt
cat urls.txt | gf xss > xss_candidates.txt
cat urls.txt | gf ssrf > ssrf_candidates.txt

# 5. Vulnerability Scanning
nuclei -l live_hosts.txt -t nuclei-templates/ -o nuclei_results.txt
```
