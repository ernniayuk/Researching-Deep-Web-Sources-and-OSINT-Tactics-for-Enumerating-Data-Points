# Researching-Deep-Web-Sources-and-OSINT-Tactics-for-Enumerating-Data-Points
This research project focused on legally and ethically gathering intelligence from deep web (non-indexed databases, academic repositories, password-protected forums) and surface web OSINT sources to enumerate data points for threat modeling and brand protection.
Techniques included using Google dorks to find exposed .env and configuration files, querying Have I Been Pwned API for credential leaks, spidering the Tor network via custom Python scripts (using requests with SOCKS5 proxies) to access .onion sites hosting breach dumps, and extracting metadata from public documents using exiftool.

The gathered data points — email addresses, hashed passwords, internal IP ranges, employee usernames — were correlated to identify potential attack vectors against the organization. For example, an OSINT sweep revealed an employee’s credentials in a PasteBin dump from a third-party forum breach, enabling proactive password rotation. All research was conducted within authorized scoping (no active exploitation, only passive collection) and findings were logged into a MISP threat intelligence platform. The project produced a repeatable OSINT playbook for quarterly external exposure assessments.

- Used Google dorks: intitle:"index of" ".env" and filetype:sql "INSERT INTO users" to locate unintentionally exposed data.
- Crawled a .onion breach forum using Python with stem library to control Tor circuit; discovered a credential dump referencing the company domain.
- Harvested email addresses from GitHub commits using git log --grep=@company.com and checked them against haveibeenpwned.com API.
- Applied theHarvester tool with Bing and Shodan APIs to enumerate subdomains (e.g., dev-api.company.com) exposing debug endpoints.
- Extracted GPS coordinates and author names from public PDFs using exiftool -csv *.pdf; identified a risk of physical facility mapping.
