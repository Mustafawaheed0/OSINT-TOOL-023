# OSINT-TOOL-023
-
## Example Scenario: "Alex Marlowe's Old Side Project"

**The situation.** Alex Marlowe is a hobbyist developer who has been online for years. Alex doesn't think of themselves as a target: there's no company, no public profile page, and nothing "secret" online. Before applying for a security-sensitive job, Alex asks a friend in the security community to check what an outsider could piece together from public information alone. Alex agrees to the check and gives Patrick three things: the username `alex_marlowe`, the email `alex@example.org`, and an abandoned domain, `old.example.com`.

*(Everything here is fictional and uses the built-in demo persona. Click **Load Fictional Demo: alex_marlowe** to reproduce it.)*

### Step 1: Consent and ownership
The consent box is ticked, confirming Alex authorized the check. Because a domain was supplied, Patrick shows a one-time TXT token (`patrick-verify=NC25023-MARLOWE-82`). Until the domain is verified, the Memory Palace module stays locked.

### Step 2: Cold Read (handle reuse)
Patrick checks the username against 15 public platforms. **11 of 15** show a profile with the same handle: GitHub, GitLab, Reddit, X, Instagram, TikTok, YouTube, Keybase, Medium, Dev.to, and HackerNews. This is the first big finding: one handle links Alex's code, social life, and writing together.

### Step 3: Tells (GitHub, email, timezone)
Alex's public GitHub activity shows a commit email, `alex@example.org`, in the repo `alex_marlowe/dotfiles-and-notes`. The timestamps of 27 public events cluster around **23:00 in UTC+3**, which suggests where Alex lives and when Alex is most active.

### Step 4: Memory Palace (old domain)
With the domain verified, Patrick finds three subdomains in certificate transparency logs (`staging.old.example.com`, `dev-portal.old.example.com`, `mail.old.example.com`) and two Wayback Machine snapshots: an old team contact page and some forgotten staging notes.

### Step 5: The Mark (breaches)
Two fictional breach records list Alex's email and username (ForumArchive-2021 and IndieWiki-2022). Only breach names and data types are shown. No passwords are ever queried.

### Step 6: The result
Patrick combines everything into an **Exposure Score of 82/100 (High Public Footprint)**:

| Category | Points |
|---|---|
| Handle reuse | +24 |
| Profile details | +16 |
| Commit email | +14 |
| Breaches | +10 |
| Timezone | +8 |
| Subdomains | +7 |
| Archive | +3 |
| **Total** | **82** |

The Findings section rates each deduction. The handle reuse (85%), commit email (90%), old domain (80%), and breach (76%) findings land in the **Certain** tier, while the timezone inference (68%) is a **Suspicion**. Each one includes an **Attacker's Playbook** note, such as using the exposed email for spear-phishing or targeting forgotten staging subdomains. The notes describe the risk so it can be fixed, and they are not instructions.

The **Red Thread** graph then shows the whole picture at once: the username in the center, with threads to the email, the domain, the timezone, and the reused platforms. Alex can click any node to see how it connects.

### Step 7: Fixing it
Patrick ends with a remediation checklist. For Alex, that means:

1. Turn on GitHub's "Keep my email addresses private" setting and commit with a no-reply address.
2. Delete unused profiles and stop reusing the same handle everywhere.
3. Shut down the old staging subdomains and remove sensitive files from public repositories.
4. Use unique passwords and multi-factor authentication, so the breach records can't lead into real logins.

Alex exports the report as JSON, Markdown, or HTML and keeps it as an audit record.

**The takeaway:** none of this required hacking. Every signal came from public information, and the real risk came from the connections between those signals.

## Download

**Get the tool**
1. Copy the code into a new text file.
2. Save it as `index.html`.
3. Double-click the file to open it in your browser.

**Download your report**
After a scan, click one of the export buttons at the bottom of the page:

- **Export JSON**: full data
- **Export Markdown**: a readable summary
- **Export HTML Report**: a page you can open or print
