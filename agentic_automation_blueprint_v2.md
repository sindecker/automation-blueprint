# The Agentic Automation Blueprint
## How to Build AI-Powered Tools That Work While You Sleep

**Author:** Matthew Mckee
**Version:** 2.0
**License:** CC BY-NC 4.0

---

> This document maps the exact method used to build Wintermute — an autonomous penetration testing agent running on OpenClaw with Claude AI. Version 2.0 reflects the complete system as actually built, not as originally planned. The same method works for any domain. If you can write down what an expert does, you can automate it.

---

## Table of Contents

1. [The Core Idea](#1-the-core-idea)
2. [What You Need Before You Start](#2-what-you-need-before-you-start)
3. [Phase 1 — Define the Domain](#3-phase-1--define-the-domain)
4. [Phase 2 — Build the Knowledge Base](#4-phase-2--build-the-knowledge-base)
5. [Phase 3 — Package as an Agent Skill](#5-phase-3--package-as-an-agent-skill)
6. [Phase 4 — Build the Runner](#6-phase-4--build-the-runner)
7. [Phase 5 — Add Deep Investigation Logic](#7-phase-5--add-deep-investigation-logic)
8. [Phase 6 — Build the Handler Ecosystem](#8-phase-6--build-the-handler-ecosystem)
9. [Phase 7 — Add the Learning System](#9-phase-7--add-the-learning-system)
10. [Phase 8 — Add AI Enrichment](#10-phase-8--add-ai-enrichment)
11. [Phase 9 — Add the Notification Layer](#11-phase-9--add-the-notification-layer)
12. [Phase 10 — Close the Loops](#12-phase-10--close-the-loops)
13. [Phase 11 — Package for Distribution](#13-phase-11--package-for-distribution)
14. [The Control Loop](#14-the-control-loop)
15. [What Version 2 Taught Us](#15-what-version-2-taught-us)
16. [Applying This to Other Domains](#16-applying-this-to-other-domains)
17. [Common Mistakes](#17-common-mistakes)
18. [The Full Stack Reference](#18-the-full-stack-reference)
19. [Templates](#19-templates)

---

## 1. The Core Idea

Most automation fails because it tries to replace expert judgment with rigid rules. The agentic approach is different: you keep the expert judgment — you just delegate it to an AI that has read everything the expert knows.

The method has three layers:

```
Layer 1 — Knowledge
  What does an expert in this domain actually do?
  Write it down in enough detail that someone new
  could follow it step by step.
  This becomes your SKILL.md.

Layer 2 — Execution  
  What tools does the expert use?
  Build a runner that calls those tools in the
  right order, captures output, and makes decisions.
  This becomes your runner script.

Layer 3 — Intelligence
  Where does the expert use judgment?
  Those are your AI enrichment points — where Claude
  reads the output and decides what it means,
  writes the analysis, or picks the next step.
```

When all three layers work together, you get an agent that can operate autonomously for low-stakes decisions and escalate to you for high-stakes ones.

**What version 1 of this blueprint described was the architecture.** What you are reading now reflects what the architecture actually becomes once you build it all the way out. The three layers are still correct. But there is a fourth layer that only becomes visible once the other three are working:

```
Layer 4 — Chains
  Findings are not endpoints. They are inputs to the next probe.
  The system needs to know what to do with every finding it produces.
  That is not a tool problem or a knowledge problem.
  It is a dispatch problem — and solving it changes everything.
```

The rest of this document shows you how to build all four.

---

## 2. What You Need Before You Start

### Infrastructure

```
An LLM with an API
  Anthropic Claude via direct API, or
  Claude via OpenRouter (cheaper entry point)
  
An agent framework
  OpenClaw — connects Claude to tools, Telegram,
  file system, and your own scripts
  
A notification channel
  Telegram bot (free, instant setup)
  Slack webhook, email, or Discord also work
  
A server to run it on
  Kali Linux VPS works for security tooling
  Any Ubuntu VPS works for most other domains
  Even a Raspberry Pi works for light automation
```

### Skills

```
Python — intermediate level
  You need to write scripts that call external tools,
  parse their output, and make simple decisions.
  You do NOT need to be a developer.

Domain expertise (or access to it)
  The AI amplifies what you know.
  If you know nothing about the domain,
  the AI will also know nothing useful.
  You need to be able to write the knowledge base.
  
Willingness to iterate
  The first version will be wrong.
  The method is to build fast, test on real tasks,
  fix what breaks, and add depth over time.
```

### Time estimate per domain

```
Week 1:  Knowledge base + basic skill file
Week 2:  Runner with core phases
Week 3:  Investigation logic + AI enrichment
Week 4:  Handler ecosystem + chains
Week 5:  Learning system + reporting
Week 6:  Packaging + distribution

Version 1 estimated 4 weeks.
Version 2 is honest: 6 weeks for something production-worthy,
because the handler ecosystem and chain logic are a week each
that the original estimate did not account for.
```

---

## 3. Phase 1 — Define the Domain

Before writing a single line of code, answer these four questions in writing:

### 3.1 What is the repeatable process?

The agent can only automate things that follow a pattern. If every engagement is completely different, you cannot automate it. Look for the pattern.

For pentesting:
```
Always: recon → scan → enumerate → test → exploit → report
The target changes. The process does not.
```

For SEO audit:
```
Always: crawl → analyse → benchmark → prioritise → report
The website changes. The process does not.
```

For invoice processing:
```
Always: extract → validate → categorise → post → archive
The invoice changes. The process does not.
```

**Write your process as a numbered list before you do anything else.**

### 3.2 Where are the decision points?

Decision points are where the process branches. They are where you need AI judgment or human input.

```
Examples of decision points:

Pentesting: "We found an exposed database.
  Do we attempt access? (requires authorization decision)
  What credentials do we try? (requires judgment)
  How deep do we go? (requires scope decision)"

SEO audit: "The site has 50,000 pages.
  Which ones matter most? (requires business context)
  Is this a duplicate content issue or intentional? (judgment)
  What's the priority order for fixes? (strategy)"

Invoice processing: "This invoice has no PO number.
  Is this a vendor exception? (requires context)
  Should it be flagged or auto-approved? (policy)"
```

**Write down every decision point. These become your gate() calls in code.**

### 3.3 What tools exist for this domain?

For every phase of your process, list the existing tools.

```
Pentesting: nmap, gobuster, nuclei, sqlmap, impacket,
            crackmapexec, nikto, wpscan, hashcat, john,
            bloodhound, testssl.sh, and many more.
SEO: screaming frog, ahrefs API, google search console API
Invoice: pdfplumber (extract), pandas (validate), quickbooks API (post)
Legal review: pdfplumber (extract), difflib (compare), spacy (NLP)
```

**You do not build tools. You orchestrate existing ones.**

### 3.4 What does good output look like?

Define the deliverable before you build anything. In Wintermute's case this evolved to include multiple output formats because different consumers need different things:

```
Pentesting (v2 — actual deliverables):
  - Markdown finding files (one per finding, machine-readable)
  - Professional PDF report with CVSS heatmap
  - SARIF 2.1.0 JSON for CI/CD integration (GitHub, GitLab, Azure)
  - GRC JSON with compliance framework mapping (NIST/PCI/ISO 27001)
  - Loot directory with evidence files
  - Engagement timeline
```

**Write a sample output before building. Then ask who reads it — and build a format for each audience.**

---

## 4. Phase 2 — Build the Knowledge Base

The knowledge base is the most important artefact you will create. It is what separates your agent from a generic AI assistant.

### 4.1 What goes in the knowledge base

The knowledge base captures:

```
1. The process — step by step, in detail
2. The decision trees — what to do when X happens
3. The tools — exact commands with flags explained
4. The edge cases — what can go wrong and how to handle it
5. The output format — what good looks like at every stage
6. The safety rules — what never to do and why
```

### 4.2 How to write it

Write it as if you are training a capable new hire who has never done this work before. Do not assume knowledge. Be specific.

Bad:
```
Scan the target for open ports.
```

Good:
```
Run a quick nmap scan first (top 1000 ports, T3 timing)
to get initial results fast without triggering IDS.
Then run a full port scan (-p-) in the background.
Save both outputs to raw/ directory.

Command:
  nmap -sV -Pn -T3 --open -p 1-1000 [TARGET] -oN raw/nmap_quick.txt

Parse open ports from output. For each open port:
  - Check the interesting ports list (see section 3.4)
  - Flag anything in the high-interest list immediately
  - Log all ports to the engagement timeline
```

### 4.3 The knowledge base is a living document

Start with what you know. Use it. When the agent makes a mistake, add the correction to the knowledge base. When you find a better approach, update it. The knowledge base improves with every engagement.

In Wintermute's case the original SKILL.md described 8 phases and approximately 40 tools. The production version handles 106 finding types, integrates 25+ tools, and has investigation chains that were not anticipated in the original document. The knowledge base grew because the real engagement process was more complex than the initial write-up captured.

### 4.4 Structure

```
knowledge_base.md (or SKILL.md for OpenClaw)
├── Activation triggers
│   When should the agent read this?
├── Safety rules (always first)
│   What must never happen?
├── Phase 1: [First phase name]
│   Tools, commands, decision points, output format
├── Phase 2: [Second phase name]
│   ...
├── Follow-up decision trees
│   If X found → do Y → if Y reveals Z → do W
├── Output templates
│   Exactly what the deliverable looks like
└── Memory and logging conventions
    How to record what happened
```

---

## 5. Phase 3 — Package as an Agent Skill

The skill file is how OpenClaw's Wintermute agent reads your knowledge base. It is the bridge between your documentation and the AI.

### 5.1 SKILL.md format

```markdown
# SKILL: [Domain Name]
# Version: 1.0
# Purpose: [One sentence]

## Activation
This skill activates when the user mentions:
- [trigger phrase 1]
- [trigger phrase 2]
When activated: read this entire file before any action.

## CRITICAL: [Safety rule that must always apply]
[The most important constraint — always first]

## Phase 1: [Name]
[Exact process with tools and commands]

## Phase 2: [Name]
...

## Follow-Up Decision Trees
[If X → then Y → then Z]

## Output Format
[Exactly what the deliverable looks like]

## Memory Conventions
[How to log and remember what happened]
```

### 5.2 Where to put it

```
~/.openclaw/workspace/skills/[domain]/SKILL.md
```

OpenClaw's agent reads this automatically when the activation triggers fire.

### 5.3 Testing your skill

Test it by asking Wintermute about a task in your domain. If it reads the skill and follows the process, it works. If it improvises or skips steps, your activation triggers or process descriptions need work.

---

## 6. Phase 4 — Build the Runner

The runner is the Python script that actually executes the process. It calls the tools, captures output, makes simple decisions, and hands complex decisions to the AI or the human.

### 6.1 Core architecture

```python
# Every runner has the same basic structure

def setup(target, mode):
    """Create workspace, log engagement start."""

def phase_1(target, eng_dir):
    """Run phase 1 tools, save output, return results."""

def phase_2(target, eng_dir, phase_1_results):
    """Run phase 2 tools, save output, return results."""

# ... more phases

def gate(severity, action, options):
    """Ask human or AI for permission on high-stakes actions."""

def record_finding(severity, title, detail, eng_dir):
    """Save a finding to the report."""

def generate_report(eng_dir):
    """Compile all findings into deliverable."""

def main():
    """Parse args, check auth, dispatch to mode."""
```

### 6.2 The gate() function — most important design decision

The gate controls the autonomy level. Get this right and the agent is useful. Get it wrong and it is either too noisy (asks about everything) or dangerous (does things without asking).

```python
AUTO_SEVERITIES = {"LOW", "INFO", "MEDIUM"}   # Do automatically
ASK_SEVERITIES  = {"HIGH", "CRITICAL"}        # Always ask first

def gate(severity, action, options):
    if severity in AUTO_SEVERITIES:
        return "auto"           # Just do it
    
    if running_in_terminal():
        return console_prompt(action, options)    # Ask on console
    else:
        return telegram_prompt(action, options)   # Ask via Telegram
```

### 6.3 Modes

Every runner should have at minimum three modes:

```
FAST mode    — quick scan, no deep investigation, report at end
FULL mode    — all phases, asks before high-stakes actions
INTERACTIVE  — one phase at a time, decision prompt after each
```

Add domain-specific modes as needed:
```
Pentesting: --mode ad       (Active Directory focused)
            --mode web      (web application only)
            --mode net      (network layer only)
            --mode retest   (re-run previous engagement, delta report)
```

The retest mode is worth calling out specifically. Once you have a finding history, you can run the same target again and produce a delta report showing what was fixed and what remains. This is extremely useful for client follow-up engagements and was not in the original design — it emerged from real use.

### 6.4 Output discipline

Every tool execution should:

```python
# 1. Print to terminal (so you can watch it run)
print(f"  ▸ {tool_name}")

# 2. Save raw output to file
save(raw_dir / f"{tool_name}_output.txt", output)

# 3. Parse for findings
findings = parse_output(output)

# 4. Feed each finding into the investigator queue
for f in findings:
    investigator.enqueue(f)

# 5. Drain the investigator queue (runs all handlers)
investigator.drain()
```

Note the change from version 1: findings are no longer recorded directly. They go into an investigator queue where the dispatch system handles them. This matters and is explained in the next section.

### 6.5 Scope enforcement

Build scope enforcement into the runner from day one, not as an afterthought:

```python
class ScopeEnforcer:
    """
    Enforces authorized scope on every action.
    Supports: exact hostname, subdomain wildcards, CIDR ranges.
    """
    def in_scope(self, target: str) -> bool:
        # Check exact match
        # Check *.domain.com wildcard
        # Check CIDR containment
        # Raise ScopeViolation if out of scope
```

Every probe and every finding generation should pass through scope enforcement. Out-of-scope targets discovered during scanning (via redirects, DNS resolution, lateral discovery) must not be automatically tested.

---

## 7. Phase 5 — Add Deep Investigation Logic

Shallow automation finds things. Deep automation investigates what it finds.

### 7.1 The investigation principle

Every finding is a door. A shallow agent logs the door exists. A deep agent opens it and looks inside. Then opens every door it finds inside that one.

```
Shallow: "Port 3306 MySQL is open."

Deep:
  MySQL open → test unauthenticated access
    → access granted → list databases
      → found 'users' table → check for plaintext passwords
        → plaintext passwords found → test on SSH
          → SSH access gained → escalate to critical finding
            → shadow file readable → feed hashes to hashcrack
              → hashes cracked → spray cracked passwords
                against all discovered services on all discovered hosts
```

That last chain — hash to crack to spray — is six levels deep. It was not designed upfront. It emerged from recognising that each step was producing output that the next logical action could use.

### 7.2 The Investigator class pattern

Build a class that holds state across the investigation chain:

```python
class Investigator:
    def __init__(self, eng_dir, target, host, interactive):
        self.queue               = deque()       # Pending findings to investigate
        self.seen                = set()         # Dedup by ftype+title
        self.findings            = []            # All recorded findings
        self.credentials         = []            # Collected — test everywhere
        self.access_gained       = []            # Confirmed access entries
        self._discovered_services = {}           # host → {service, ...}
        self._scope              = []            # Authorized scope
        self.graph               = CapabilityGraph()  # Multi-hop reasoning
    
    def enqueue(self, finding):
        """Add finding to investigation queue with dedup."""
    
    def drain(self):
        """Process all queued findings, running their handlers."""
    
    def _dispatch(self, finding):
        """Route finding to its handler method."""
```

### 7.3 The dispatch table

The dispatch table is the heart of the system. It maps every finding type to the handler that knows what to do with it:

```python
_dispatch = {
    # Network services
    "ssh_exposed":          self._h_ssh,
    "mysql_exposed":        self._h_mysql,
    "redis_exposed":        self._h_redis,
    "smb_exposed":          self._h_smb,
    "ldap_exposed":         self._h_ldap,
    "kubernetes_exposed":   self._h_kubernetes,
    
    # Web vulnerabilities
    "sqli_confirmed":       self._h_sqli_confirmed,
    "xss_confirmed":        self._h_xss_confirmed,
    "rce_confirmed":        self._h_rce,
    "lfi_confirmed":        self._h_lfi,
    "ssrf_confirmed":       self._h_ssrf,
    "open_redirect":        self._h_open_redirect,
    
    # Credentials
    "credential_found":     self._h_credential_found,
    "credential_reuse":     self._h_credential_reuse,
    
    # Active Directory
    "kerberoasting":        self._h_kerberoasting,
    "asrep_roasting":       self._h_asrep_roasting,
    "dcsync":               self._h_dcsync,
    "pass_the_hash":        self._h_pass_the_hash,
    "lsass_dump":           self._h_lsass_dump,
    
    # Cloud
    "cloud_access_gained":  self._h_cloud_enum,
    "aws_key_exposed":      self._h_aws_validation,
    
    # ... 80+ more
}
```

**The dispatch table is a design decision with long-term consequences.** Every ftype you add commits you to writing a handler. Every handler you write should produce child findings that chain into further handlers. Plan the ftype taxonomy carefully before you start — it is hard to rename things once a finding journal exists.

### 7.4 Investigation depth rules

```
Level 1 — Confirm the finding
  Verify it is actually exploitable, not just present.
  Example: .env file exists AND is readable AND contains secrets.

Level 2 — Extract value
  Get the actual data that proves the impact.
  Example: Download the .env, parse the credentials, list what was exposed.

Level 3 — Follow the chain
  Use what you found to find more.
  Example: Test extracted credentials against SSH, FTP, admin panels.

Level 4 — Assess blast radius
  How much damage could an attacker do with this?
  Example: SSH access → shadow file → crack hashes → spray all services.
```

### 7.5 Concurrent handler execution

Once you have more than a handful of handlers, sequential execution becomes too slow. Implement a thread pool:

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def drain(self):
    """Process all queued findings with concurrent handler execution."""
    with ThreadPoolExecutor(max_workers=4) as pool:
        futures = {}
        while self.queue:
            finding = self.queue.popleft()
            handler = self._dispatch.get(finding.ftype)
            if handler:
                future = pool.submit(handler, finding)
                futures[future] = finding
        
        for future in as_completed(futures):
            # Handle exceptions per-finding without stopping the drain
            try:
                future.result()
            except Exception as e:
                self._log_handler_error(futures[future], e)
```

**Important:** Concurrent handlers mean shared state must be protected. Use locks around queue writes, seen-set updates, and credential list appends. One bad host must not stop the scan — swallow handler exceptions gracefully.

### 7.6 The loot directory

Everything valuable goes in a loot directory:

```
engagement/
└── loot/
    ├── shadow_10.0.0.1.txt           # Shadow file dump
    ├── secretsdump_dc.corp.local.txt # DCSync dump
    ├── kerberoast_dc.corp.local.txt  # TGS hashes
    ├── asrep_dc.corp.local.txt       # AS-REP hashes
    ├── hashcrack_kerberoast_dc.txt   # Crack report
    ├── github_repos.json             # GitHub token loot
    ├── sqli_databases.txt            # SQL injection dump
    ├── graphql_introspection.json    # GraphQL schema
    ├── aws_identity.json             # AWS credentials valid
    └── open_redirect_target.com.txt  # Unconfirmed redirects
```

This is your evidence trail and your proof of impact. Raw output goes here before it goes anywhere else.

---

## 8. Phase 6 — Build the Handler Ecosystem

This phase did not exist in version 1. It is the difference between a scanner and an agent.

### 8.1 What a handler actually is

A handler is a function that takes a confirmed finding and decides what to do next. It can:

```
1. Probe deeper (run more tools against the confirmed surface)
2. Extract loot (download the file, dump the database)
3. Escalate (create a higher-severity child finding)
4. Chain (enqueue new findings that trigger their own handlers)
5. Register service (tell the credential spray system what's open)
6. Notify (trigger a Telegram alert for critical findings)
```

A good handler does several of these in sequence. A great handler knows when to stop.

### 8.2 Handler anatomy

```python
def _h_redis_exposed(self, f, deep=True):
    """
    Redis port open → test unauthenticated access.
    Chain: redis_exposed → redis_access → rce_confirmed (via SLAVEOF)
    """
    host = f.extra.get("host", self.host)
    self._register_service(host, "redis")  # For credential spray
    
    # Level 1: Confirm
    result = run_silent(["redis-cli", "-h", host, "PING"], timeout=8)
    if "PONG" not in result:
        return
    
    # Level 2: Extract value
    keys    = run_silent(["redis-cli", "-h", host, "KEYS", "*"], timeout=10)
    dbsize  = run_silent(["redis-cli", "-h", host, "DBSIZE"],    timeout=5)
    self._save_loot(f"redis_{host}_dump.txt", keys)
    
    # Level 3: Chain
    self._enqueue_child(f, "CRITICAL", "redis_exposed",
        f"Redis Unauthenticated — {host}",
        f"No auth required. {dbsize.strip()} keys accessible.",
        evidence=keys[:300],
        extra={"host": host, "service": "redis"})
    
    # Level 4: Blast radius
    if deep:
        self._enqueue_child(f, "HIGH", "rce_confirmed",
            f"Redis RCE Vector — SLAVEOF — {host}",
            "Unauthenticated Redis can be used as SLAVEOF master "
            "to write arbitrary files to disk.",
            extra={"host": host, "method": "slaveof"})
```

### 8.3 The credential spray ecosystem

Credentials found anywhere must be tested against services found everywhere. This requires two components that must be built together:

**Service registry** — every network service handler registers itself:
```python
def _register_service(self, host: str, service: str) -> None:
    """Called by every network handler. Feeds credential spray."""
    if host not in self._discovered_services:
        self._discovered_services[host] = set()
    self._discovered_services[host].add(service.lower())
```

**Cross-host spray** — every credential triggers spray against all registered services:
```python
def _h_credential_reuse(self, f, deep=True):
    """Spray every found credential against every discovered service."""
    
    # Get all hosts and their services
    targets = self._all_spray_targets()
    
    SPRAY_FN = {
        "ssh":        self._spray_ssh,
        "mysql":      self._spray_mysql,
        "smb":        self._spray_smb,
        "redis":      self._spray_redis,
        "postgresql": self._spray_postgresql,
        "mssql":      self._spray_mssql,
        "winrm":      self._spray_winrm,
        "ldap":       self._spray_ldap,
        "mongodb":    self._spray_mongodb,
        # ... 13 services total
    }
    
    users = [username] if username else QUICK_USERNAMES[:8]
    
    for host, host_services in targets.items():
        if not self._in_scope(host):
            continue
        for svc in host_services:
            fn = SPRAY_FN.get(svc)
            if fn:
                fn(f, host, value, users)
```

This closes the loop: a credential found via SQL injection gets sprayed against an SMB service discovered by the network scanner on a different host. Without the registry, those two findings would never connect.

### 8.4 The hash-crack-spray loop

This is the deepest chain in the system:

```
Shadow file readable
  → save to loot
  → feed to _crack_hashes()
    → hashcrack identifies hash type
    → hashcrack runs hashcat/john with smart wordlist selection
    → cracked passwords emitted as credential_found findings
      → _h_credential_found picks them up
        → _h_credential_reuse sprays against all discovered services
          → SSH access gained on different host
            → escalate to CRITICAL
```

The `_crack_hashes()` helper makes this composable — any handler that produces hash content can feed it in and the rest of the chain runs automatically:

```python
def _crack_hashes(self, f, hash_content, hash_file=None,
                  context="", host="", timeout=300, mode="fast"):
    """
    Feed hashes to hashcrack. Re-inject cracked passwords into spray pipeline.
    Works for: shadow files, secretsdump NTLM, kerberoast TGS,
               AS-REP hashes, DCSync dumps, LSASS dumps.
    """
    from hashcrack import crack_file, crack_batch, format_for_report
    
    results = crack_file(str(hash_file)) if hash_file else crack_batch(lines)
    cracked = [r for r in results if r.cracked]
    
    for r in cracked:
        # Re-inject as credential_found → triggers full spray
        self._enqueue_child(f, "CRITICAL", "credential_found",
            f"Hash Cracked — {r.hash_type} — {context}",
            f"Password recovered: {r.plaintext[:4]}***",
            extra={
                "value":         r.plaintext,
                "username":      r.username,
                "test_services": [],  # spray all discovered
            })
```

Wired into: shadow file dumps, secretsdump NTLM, kerberoast TGS hashes, AS-REP hashes, DCSync full domain dumps, LSASS dumps, SQLi shadow reads.

### 8.5 The CapabilityGraph

For multi-hop chains that require reasoning rather than pattern matching:

```python
class CapabilityGraph:
    """
    Tracks what capabilities have been unlocked and what they enable.
    
    Example: 
    ssh_access → can_read_files → can_read_shadow → can_crack_hashes
    smb_admin  → can_run_secretsdump → can_dcsync → can_create_golden_ticket
    """
    
    def add(self, capability, context):
        """Record a newly unlocked capability."""
    
    def enables(self, capability) -> list[str]:
        """Return what next capabilities this unlocks."""
    
    def suggest_next(self) -> list[Action]:
        """Given current state, what should we try next?"""
```

This is more complex than simple dispatch and is appropriate when the action to take depends on the combination of capabilities, not just a single finding.

---

## 9. Phase 7 — Add the Learning System

The learning system makes the second engagement better than the first.

### 9.1 What to record

```python
class EngagementMemory:
    """
    Persists across engagements at ~/.openclaw/memory/
    Records what worked, what the target ran, and what tended to co-occur.
    """
    
    def record_confirmed_finding(self, ftype, target_hash):
        """This finding type was confirmed on a target of this profile."""
    
    def record_payload_result(self, payload, ftype, hit):
        """This payload produced (or did not produce) a hit for this ftype."""
    
    def record_tech_pattern(self, tech_stack, ftypes):
        """Targets running this stack tended to have these vulnerabilities."""
```

### 9.2 How the learning system feeds forward

```
Before scan:
  memory.get_payload_order("xss")
    → Returns payloads ranked by historical hit rate for this target type
    → WebScanner uses this order instead of a static list

Before probe:
  memory.get_likely_ftypes(tech_stack)
    → Returns finding types that commonly appear with this tech stack
    → NetworkScanner prioritises those probes

After finding:
  memory.get_cooccurring_ftypes("sqli_confirmed")
    → Returns finding types that historically follow SQLi
    → Investigator proactively enqueues those handlers
```

### 9.3 What not to record

```
Do NOT record: raw IP addresses, hostnames, client names
  (Hostname hashing via SHA-256 truncated to 16 chars)
  
Do NOT record: finding content, evidence, loot
  (The learning system learns patterns, not data)

DO record: finding type presence/absence, payload hit rates,
           tech stack → vulnerability correlations
```

### 9.4 Storage

```
~/.openclaw/memory/
├── finding_journal.jsonl    # One line per engagement finding
├── payload_scores.json      # Hit rates per payload per ftype
├── tech_patterns.json       # Tech stack → common ftypes
└── cooccurrence.json        # ftype A tends to co-occur with ftype B
```

---

## 10. Phase 8 — Add AI Enrichment

AI enrichment is where Claude reads your raw findings and writes the parts that require judgment and expertise.

### 10.1 What to enrich

Do not enrich everything. AI enrichment adds value where:

```
✅ Enrich:
  Business impact — translating technical findings to business risk
  Remediation — generating specific fix instructions
  Prioritisation — ranking findings by real-world impact
  Executive summary — distilling 50 findings to 3 paragraphs
  Attack narrative — constructing the story of what an attacker could do
  Compliance mapping — NIST, PCI-DSS, ISO 27001, CIS Controls

❌ Do NOT enrich:
  Raw evidence — Claude should not invent or modify evidence
  Timestamps — factual, must be accurate
  Tool output — must be verbatim from the tool
  Scope decisions — human judgment required
  CVSS scores — use the scoring engine (cvss.py), not AI guessing
```

### 10.2 The enrichment pattern

```python
def enrich_finding(severity, title, detail, target, cvss_score):
    """Call Claude to generate impact and remediation."""
    
    prompt = f"""
    Finding: [{severity}] {title}
    Detail: {detail}
    Target: {target}
    CVSS Score: {cvss_score}
    
    Write:
    [IMPACT] Business impact in plain language (2-3 sentences).
    Reference specific business risks (data breach, regulatory, operational).
    
    [REMEDIATION] Specific fix with exact commands or config changes.
    Immediate action (24h) and short-term (1 week).
    """
    
    response = call_api(prompt)
    impact, remediation = parse_response(response)
    return impact, remediation
```

### 10.3 Model selection for enrichment

```
Primary model (reasoning, decisions): claude-sonnet-4-6
Enrichment model (writing, analysis):  claude-haiku-4-5

Haiku is significantly cheaper and fast enough for batch enrichment.
Only use Sonnet when you need deep reasoning.
```

### 10.4 Enrichment timing

```
During scan:     Run tools, record findings, save raw output.
                 Speed matters. Do not call the API per finding.

At report time:  Loop through all findings, call API once per finding,
                 write impact and remediation into each finding file,
                 then generate the report from enriched files.
```

### 10.5 CVSS scoring

Do not rely on AI to estimate CVSS scores. Build a scoring engine:

```python
# cvss.py
def score(attack_vector, attack_complexity, privileges_required,
          user_interaction, scope, confidentiality,
          integrity, availability) -> float:
    """CVSS v3.1 scoring. Returns float 0.0–10.0."""
```

Feed the score to the enrichment prompt as context. Let Claude explain what the score means, not calculate it.

### 10.6 Compliance framework tagging

Map every ftype to the frameworks it violates:

```python
COMPLIANCE_MAP = {
    "sqli_confirmed": {
        "NIST": ["SI-10", "SA-11"],
        "PCI":  ["6.2.4", "6.3.2"],
        "ISO":  ["A.14.2.5", "A.14.2.8"],
        "CIS":  ["16.1", "16.12"],
    },
    "credential_found": {
        "NIST": ["IA-5", "AC-2"],
        "PCI":  ["8.3.1", "8.4.1"],
        # ...
    },
    # 60+ ftypes mapped
}
```

Include framework citations in the finding file so the report can generate a compliance impact section without any AI involvement — facts only.

---

## 11. Phase 9 — Add the Notification Layer

The notification layer is what makes the agent autonomous. Without it, you have to watch it run. With it, it runs while you do other things and tells you when it needs you.

### 11.1 Telegram is the right choice for most use cases

```
Why Telegram:
  Free API with no rate limits for bots
  Instant delivery on mobile
  Supports formatted messages (HTML/Markdown)
  Works via polling — no public webhook endpoint needed
  Users already have it installed
  
Setup:
  1. Message @BotFather → /newbot
  2. Copy bot token
  3. Message your bot → get chat ID from getUpdates
  4. Done — 5 minutes total
```

### 11.2 Notification architecture

```
Four types of notifications:

1. SILENT — background updates, no sound
   Used for: phase starting, tool running, low findings

2. NORMAL — standard notification with sound
   Used for: phase complete, medium findings, summaries

3. ALERT — immediate attention required
   Used for: high findings, errors, engagement complete

4. DECISION REQUEST — waits for your reply before continuing
   Used for: critical findings, high-stakes actions
```

### 11.3 The wait_for_reply pattern

This is the key to human-in-the-loop automation:

```python
def wait_for_reply(valid_choices, timeout=300):
    """Poll Telegram for user response. Return choice or 'timeout'."""
    # Send message with numbered options
    # Poll getUpdates every 20 seconds
    # Return user's choice when received
    # Default to safe option on timeout
```

The agent sends a message with options, then pauses and polls for your reply. You reply with a number from your phone. The agent continues with your chosen option.

### 11.4 What to notify

```
Notify at:
  ✅ Engagement start (with target and mode)
  ✅ Phase complete (with summary)
  ✅ Every HIGH or CRITICAL finding (immediately)
  ✅ Decision required (with options)
  ✅ Engagement complete (with finding counts and report path)
  ✅ Errors (immediately)

Do NOT notify at:
  ❌ Every tool execution (too noisy)
  ❌ Low/Info findings (unless in verbose mode)
  ❌ Intermediate scan progress
```

---

## 12. Phase 10 — Close the Loops

This phase has no equivalent in version 1. It is the work that converts a collection of features into a system.

### 12.1 What a closed loop looks like

An open loop produces output that is never consumed:
```
Nikto finds a phpinfo.php → writes to raw/nikto_raw.txt → stops
```

A closed loop routes every output to the next action:
```
Nikto finds a phpinfo.php
  → parse line → create finding("HIGH", "debug_enabled", ...)
    → enqueue → _h_debug_enabled fires
      → confirms info exposure
        → enqueues child finding for report
```

### 12.2 The deduplication requirement

As chains get deeper, the same finding will be produced by multiple paths. Without deduplication you get:
- 5× `ssl_tls_weak` (from different SSL probes)
- 4× `smb_exposed` (from different SMB methods)
- Noise that drowns out signal in the report

Deduplicate at the queue level, not the finding level:

```python
def enqueue(self, finding):
    """Add finding, skip if already seen."""
    dedup_key = f"{finding.ftype}|{finding.title[:60]}"
    with self._seen_lock:
        if dedup_key in self.seen:
            return
        self.seen.add(dedup_key)
        self.queue.append(finding)
```

For network scanners that emit findings from multiple probes, also deduplicate at the emission point:

```python
# In NetworkScanner
def _enqueue(self, severity, ftype, title, ...):
    dedup_key = f"{ftype}|{title[:60]}"
    if dedup_key in self._seen:
        return
    self._seen.add(dedup_key)
    self.inv.enqueue(...)
```

### 12.3 The SARIF output loop

Modern development teams use CI/CD pipelines. Your scanner should produce output they can consume without manual steps:

```json
{
  "$schema": "https://raw.githubusercontent.com/.../sarif-schema-2.1.0.json",
  "version": "2.1.0",
  "runs": [{
    "tool": { "driver": { "name": "Wintermute", "rules": [...] } },
    "results": [...]
  }]
}
```

SARIF 2.1.0 is consumed natively by GitHub Advanced Security, GitLab SAST, and Azure DevOps. Including it means your findings appear directly in pull request comments without any integration work on the client side.

Key SARIF features to implement:
- One rule per finding type (not per finding instance)
- CWE tags on rules (60+ ftype → CWE mappings)
- OWASP Top 10 2021 category tags
- `security-severity` scores for GitHub severity sorting
- URL-based `locations` for clickable links in PR comments

### 12.4 What "closing the loop" looks like in practice

For Wintermute, these were the loops that needed closing after the core system was built:

```
Nikto/WPScan output → text files only
  Closed: inline parsing during Phase 3, route into investigator queue

Network scanner findings → possible duplicates
  Closed: per-scanner _seen set in _enqueue(), same key as global dedup

Open redirect handler → always emitted finding, no verification
  Closed: real curl probe with evil.example.com, OAuth context escalation

Kerberoast/AS-REP → raw hashcat subprocess call
  Closed: route through _crack_hashes() → crack → spray loop

Credential found → only sprayed SSH and MySQL
  Closed: _discovered_services registry, 13-service cross-host spray

Hash-producing handlers → no cracking
  Closed: _crack_hashes() wired into shadow, secretsdump, DCSync, LSASS

Findings → Markdown and PDF only
  Closed: SARIF 2.1.0 generator, GRC JSON compliance output
```

Each of these took about half a day to close. Plan for a full week of loop-closing after the core system is working.

---

## 13. Phase 11 — Package for Distribution

A tool that only runs on your machine has limited value. A tool that anyone can install in 5 minutes has product value.

### 13.1 The install script

One command should set everything up:

```bash
#!/bin/bash
# install.sh — One-command setup

set -e

echo "Installing [Tool Name]..."

# Check dependencies
command -v python3 || { echo "Python 3 required"; exit 1; }
command -v pip3    || { echo "pip3 required"; exit 1; }

# Install Python dependencies
pip3 install reportlab anthropic --break-system-packages

# Create directory structure
mkdir -p ~/.openclaw/workspace/{skills/[domain],pentest-toolkit,memory}

# Copy files
cp SKILL.md ~/.openclaw/workspace/skills/[domain]/SKILL.md
cp *.py ~/.openclaw/workspace/[domain]-toolkit/
chmod +x ~/.openclaw/workspace/[domain]-toolkit/*.sh

# Check tools
echo "Checking required tools..."
python3 ~/.openclaw/workspace/[domain]-toolkit/runner.py --tools

echo "Installation complete."
echo "Test with: python3 pentest.py --mode fast --target https://example.com"
```

### 13.2 Docker container

For consistent deployment across machines:

```dockerfile
FROM kalilinux/kali-rolling

# Install security tools
RUN apt-get update && apt-get install -y \
    nmap gobuster nikto sqlmap nuclei \
    impacket-scripts crackmapexec \
    hashcat john sshpass evil-winrm \
    python3 python3-pip

# Install Python dependencies
RUN pip3 install reportlab anthropic --break-system-packages

# Copy toolkit
WORKDIR /opt/wintermute
COPY . .
RUN chmod +x *.sh

ENTRYPOINT ["python3", "pentest.py"]
```

### 13.3 ClaWHub packaging

To list your skill on ClaWHub (OpenClaw's skill marketplace):

```json
{
  "name": "your-skill-name",
  "version": "2.0.0",
  "description": "One sentence describing what this skill does",
  "author": "Your Name",
  "license": "CC-BY-NC-4.0",
  "entrypoint": "SKILL.md",
  "activation": ["keyword1", "keyword2"],
  "tools_required": ["tool1", "tool2"],
  "openclaw_version": ">=2026.1.0"
}
```

### 13.4 Gumroad product structure

```
What to sell:
  Tier 1 — $29: Files + documentation
    All source files (runner, skill, enrichment, PDF, SARIF)
    Installation guide
    Video walkthrough (screen record a real run)
    
  Tier 2 — $79: Files + setup session
    Everything in Tier 1
    45-minute setup call via Calendly
    Custom configuration for their environment
    
  Tier 3 — $149+/month: Done-for-you service
    You run engagements using the tool
    They receive professional PDF reports + SARIF output
    Monthly retainer

Cross-sell strategy:
  Sell the knowledge base (playbook) separately — $19
  Sell the automation tool — $29-79
  Total customer value — $48-98+
  Both products reinforce each other
```

---

## 14. The Control Loop

The full system works as a control loop. Understanding this loop helps you debug it when something goes wrong.

```
┌────────────────────────────────────────────────────────────────┐
│                           YOU                                  │
│  (Telegram, terminal, or scheduled cron)                       │
└────────────────────┬────────────────────▲──────────────────────┘
                     │ command             │ decision request
                     ▼                    │
┌────────────────────────────────────────────────────────────────┐
│                   WINTERMUTE (OpenClaw)                        │
│  Reads SKILL.md → understands domain                          │
│  Calls pentest.py → executes process                           │
│  Reads findings → decides what to escalate                     │
└────────────────────┬────────────────────▲──────────────────────┘
                     │ calls               │ findings
                     ▼                    │
┌────────────────────────────────────────────────────────────────┐
│               RUNNER (pentest.py)                              │
│  setup_engagement()   → workspace, scope, Telegram             │
│  phase_recon()        → passive recon                          │
│  phase_scan()         → nmap → feed nmap → network scanner     │
│  phase_enum()         → gobuster → nikto → web scanner         │
│  phase_vuln()         → sqlmap → nuclei                        │
│  _generate_report()   → markdown + PDF + SARIF + GRC JSON      │
│  summarise_engagement() → learning system record               │
└────────────────────┬────────────────────▲──────────────────────┘
                     │ enqueue             │ children
                     ▼                    │
┌────────────────────────────────────────────────────────────────┐
│               INVESTIGATOR (investigate_final.py)              │
│  queue + seen set (dedup)                                      │
│  drain() → concurrent handler execution (4 workers)            │
│  _dispatch → 106 handlers                                      │
│  _discovered_services → cross-host credential spray            │
│  _crack_hashes() → hash → crack → spray loop                   │
│  CapabilityGraph → multi-hop reasoning                         │
└────────────────────┬────────────────────▲──────────────────────┘
                     │ calls               │ raw output
                     ▼                    │
┌────────────────────────────────────────────────────────────────┐
│               TOOLS (domain-specific)                          │
│  nmap / gobuster / sqlmap / nuclei / nikto / wpscan            │
│  impacket / crackmapexec / bloodhound                          │
│  hashcat / john (via hashcrack.py)                             │
│  testssl.sh / enum4linux-ng / ldapsearch                       │
│  redis-cli / psql / mysql / mongosh / sqlcmd                   │
│  curl / sshpass / evil-winrm / xfreerdp                        │
└────────────────────────────────────────────────────────────────┘
```

When the loop breaks, the failure is almost always in one of four places:

```
1. SKILL.md — agent does not know what to do
   Fix: Add more detail to the relevant phase

2. gate() logic — wrong decisions about what to auto-run
   Fix: Adjust severity thresholds

3. Parser — tool output not correctly parsed into findings
   Fix: Update the regex or parsing logic for that tool

4. Handler — finding produced but no handler exists for that ftype
   Fix: Add the handler, or add the ftype to the dispatch table
```

---

## 15. What Version 2 Taught Us

The original blueprint described how to build an agentic tool. The real build taught some things the blueprint did not anticipate.

### The dispatch table grows

The original design had 20 finding types. Production has 106. Every new tool you integrate, every new vulnerability class you want to detect, adds to the dispatch table. Plan for this — name your ftypes systematically, document the taxonomy, and reserve namespace for related types from the start.

### Chains are more valuable than handlers

Adding a new handler increases coverage by one finding type. Closing a loop between two existing handlers multiplies coverage. The work that produced the most detection improvement was not writing new handlers — it was connecting existing ones. The hash-crack-spray loop added more findings per engagement than any single new handler.

### Tests are the real design document

The original design was in the SKILL.md and the architecture notes. The production design is in `test_integration.py`. When you write a test for a handler, you are forced to define exactly what the handler should do, what inputs it accepts, and what outputs it produces. Write tests as you build, not after.

### The learning system pays off slowly

The memory system adds complexity upfront and returns value gradually — only after you have run enough engagements to accumulate meaningful signal. For a first build, skip the learning system and add it later. For a mature tool serving repeat engagements, it becomes one of the most valuable components.

### Multiple output formats are not optional

The first report was a PDF. Then a client asked for something they could import into their vulnerability management platform. Then a developer team wanted SARIF so findings appeared in their PR workflow. Then a compliance team wanted GRC-tagged JSON. The lesson: build the finding data structure to be output-format-agnostic from the start. Generate format-specific outputs from the same underlying finding objects.

---

## 16. Applying This to Other Domains

The method is domain-agnostic. Here is how it maps to four other domains:

### SEO Audit Agent

```
Domain process:
  1. Crawl site (screaming frog or custom crawler)
  2. Technical analysis (speed, mobile, structured data)
  3. Content analysis (duplicates, thin content, keyword gaps)
  4. Backlink analysis (toxic links, opportunities)
  5. Competitor benchmarking (gap analysis)
  6. Prioritised recommendations (effort/impact matrix)
  7. Report generation

Key tools:
  scrapy or httpx (crawling)
  lighthouse CLI (performance/technical)
  ahrefs/semrush API (backlinks, keywords)
  google search console API (real performance data)

AI enrichment points:
  - Interpreting what a technical issue means for rankings
  - Writing client-ready recommendation copy
  - Prioritising the fix list by business impact

Gate decisions:
  - Large site crawls (>50k pages): ask before starting
  - Competitor data pulls: confirm which competitors
  - API cost overrun: alert if estimated cost exceeds threshold

Handler ecosystem note:
  "Page speed < 2s" is a finding.
  What does the handler do? Identify the specific resources causing it.
  Then what? Enqueue a "large uncompressed image" finding for each one.
  Then what? Generate a specific remediation for each image.
  This is the chain. It applies to every domain.
```

### Legal Document Review Agent

```
Domain process:
  1. Extract text from documents (PDF/DOCX)
  2. Identify document type and parties
  3. Extract key clauses (liability, IP, termination, payment)
  4. Flag non-standard or missing clauses
  5. Compare against template/standard
  6. Risk assessment
  7. Summary report with flagged items

Key tools:
  pdfplumber (PDF extraction)
  python-docx (Word extraction)
  spacy (NLP — entity extraction)
  difflib (clause comparison)

AI enrichment points:
  - Interpreting what a non-standard clause means in practice
  - Risk rating of flagged items
  - Plain language summary for non-lawyer clients

Gate decisions:
  - Documents >100 pages: confirm before full analysis
  - High-risk flags: alert human for review before report delivery
```

### Invoice Processing Agent

```
Domain process:
  1. Monitor email/folder for new invoices
  2. Extract data (vendor, amount, date, line items, PO)
  3. Validate against PO database
  4. Check for duplicates
  5. Categorise to chart of accounts
  6. Post to accounting system (or queue for approval)
  7. Archive with audit trail

Key tools:
  pdfplumber (invoice extraction)
  pandas (validation and dedup)
  quickbooks/xero API (posting)
  sqlalchemy (local database)

AI enrichment points:
  - Categorising ambiguous line items
  - Identifying unusual charges or patterns
  - Writing exception summaries for human review

Gate decisions:
  - Invoices over threshold amount: always require human approval
  - New vendors: flag for vendor onboarding
  - Discrepancies with PO: hold and alert
```

### Code Review Agent

```
Domain process:
  1. Clone/pull repository
  2. Static analysis (linting, type checking)
  3. Security scan (secrets, vulnerabilities)
  4. Complexity analysis (cyclomatic complexity, coupling)
  5. Test coverage check
  6. Dependency audit
  7. Review summary with prioritised issues

Key tools:
  bandit (Python security)
  semgrep (multi-language static analysis)
  truffleHog (secrets scanning)
  coverage.py (test coverage)
  safety (dependency vulnerabilities)

AI enrichment points:
  - Explaining what a finding means in context
  - Suggesting specific code fixes
  - Summarising overall code health

Gate decisions:
  - Critical secrets found: immediately alert, pause
  - Production branch changes: stricter thresholds

SARIF output note:
  Code review agents should produce SARIF as a first-class output.
  GitHub and GitLab consume it natively. Your findings appear inline
  in the PR diff with no integration work.
```

---

## 17. Common Mistakes

### Mistake 1 — Starting with code instead of knowledge

**What happens:** You build a runner that calls tools but the agent has no context for what the output means. It runs commands but cannot interpret results.

**Fix:** Write SKILL.md first. The code is just automation of the knowledge. The knowledge has to exist before the automation can work.

### Mistake 2 — Too much autonomy too soon

**What happens:** The agent takes destructive actions without asking. Data gets modified, systems get broken, clients get angry.

**Fix:** Default everything to ASK. Start with every action requiring confirmation. Add AUTO for phases only after you have watched them run correctly at least five times.

### Mistake 3 — Notifications that cry wolf

**What happens:** The agent sends a notification for every tool execution. You mute it. You miss the critical alert.

**Fix:** Silent for operations. Normal for phase completions. Loud only for HIGH and CRITICAL. Maximum two notifications per phase under normal conditions.

### Mistake 4 — Enriching raw evidence

**What happens:** Claude generates plausible-sounding but incorrect evidence. The report looks professional but contains fabricated technical details.

**Fix:** Never ask Claude to generate or summarise evidence. Evidence must be verbatim from tool output. Claude writes impact and remediation only — never the What Happened section.

### Mistake 5 — Single-mode tools

**What happens:** The tool always runs all phases. When you just want a quick recon, you wait 45 minutes for a full scan.

**Fix:** Build modes from day one. FAST, FULL, INTERACTIVE at minimum. Add domain-specific modes for the most common use cases (and `--retest` for delta engagements).

### Mistake 6 — Not saving raw output

**What happens:** A finding is logged but the raw tool output that produced it is not saved. You cannot verify the finding or reproduce it.

**Fix:** Always save raw output to a file before parsing it. The parsed finding is a summary. The file is the evidence.

### Mistake 7 — Hardcoded paths and usernames

**What happens:** The tool works on your machine but breaks on anyone else's because you hardcoded `/home/matthew/` everywhere.

**Fix:** Use `Path.home()` for home directory. Use environment variables for credentials. Use argparse for configuration. No hardcoded paths anywhere.

### Mistake 8 — Not deduplicating findings

**What happens:** The same finding appears 5 times in the report because multiple probes found the same thing. Clients lose confidence.

**Fix:** Deduplicate at the queue level using a `(ftype, title[:60])` key. Also deduplicate at the emission point for scanners that run multiple probes against the same surface.

### Mistake 9 — Building handlers without chains

**What happens:** You build 30 handlers. Each one logs a finding and stops. The system is a better scanner but not an agent.

**Fix:** Every handler should ask: what does this finding enable? Write at least one child finding per handler. The child findings drive the next generation of probes.

### Mistake 10 — Skipping scope enforcement

**What happens:** The agent discovers a subdomain via DNS, automatically tests it, and triggers a finding on a target that was not in scope. Legal problem.

**Fix:** Build a ScopeEnforcer that wraps every outbound action. Every host every probe attempts to contact must pass scope validation first.

---

## 18. The Full Stack Reference

A complete agentic automation stack for any domain:

```
File                        Purpose
──────────────────────────────────────────────────────────────────
SKILL.md                    Knowledge base — what the agent knows
pentest.py                  Orchestrator — phases, gates, report
investigate_final.py        Investigation engine — 106 handlers
investigate_web_scanner.py  Active web scanner — forms, SQLi, XSS
investigate_network_scanner.py  Network scanner — 78 ports, 25 CVEs
investigate_mitm.py         Transport security — TLS, cleartext
investigate_enrichment.py   AI enrichment patches — CVSS, MITRE
investigate_memory.py       Learning system — payload scores, patterns
hashcrack.py                Hash identification and cracking
credentials.py              Credential registry and reuse testing
cvss.py                     CVSS v3.1 scoring engine
cve_db.py                   Version → CVE matching (29 families)
remediation_db.py           Remediation templates by ftype
report_pdf.py               PDF report with heatmap
report_sarif.py             SARIF 2.1.0 for CI/CD integration
install.sh                  One-command setup
Dockerfile                  Containerised deployment
skill.json                  ClaWHub marketplace manifest
test_integration.py         Integration test suite (289 tests)
README.md                   Documentation

Total: ~20 files for a complete production system
(vs 8 estimated in version 1)
```

### Folder structure

```
wintermute/
├── README.md
├── install.sh
├── Dockerfile
├── skill.json
├── pentest.py
├── investigate_final.py
├── investigate_web_scanner.py
├── investigate_network_scanner.py
├── investigate_mitm.py
├── investigate_enrichment.py
├── investigate_memory.py
├── hashcrack.py
├── credentials.py
├── cvss.py
├── cve_db.py
├── remediation_db.py
├── report_pdf.py
├── report_sarif.py
├── test_integration.py
└── skills/
    └── pentest/
        └── SKILL.md

Engagement output:
engagements/
└── target.com_2026-03-01/
    ├── SCOPE.md
    ├── timeline.md
    ├── raw/                    # All tool outputs
    ├── loot/                   # Extracted valuable data
    └── report/
        ├── findings/           # One .md per finding
        ├── report.md           # Full markdown report
        ├── report.pdf          # PDF for clients
        ├── sarif.json          # For CI/CD pipelines
        └── grc.json            # For compliance teams
```

---

## 19. Templates

### SKILL.md template

```markdown
# SKILL: [Domain Name]
# Version: 1.0
# Purpose: [One sentence]

## Activation
This skill activates when the user mentions:
- [trigger 1]
- [trigger 2]
When activated: read this entire file before any action.

## CRITICAL: [Safety rule]
[Most important constraint, always first]

## Setup
[How to initialise a new engagement/task]

## Phase 1: [Name]
[Process, tools, commands, output format]

## Phase 2: [Name]
[...]

## Decision Trees
[If X found → do Y → if Y shows Z → do W]

## Output Format
[Exact deliverable format]

## Memory Conventions
[How to log and remember]
```

### gate() template

```python
AUTO_SEVERITIES = {"LOW", "INFO", "MEDIUM"}
ASK_SEVERITIES  = {"HIGH", "CRITICAL"}

def gate(severity: str, action: str,
         options: list[str] = None) -> str:
    if severity.upper() in AUTO_SEVERITIES:
        return "auto"
    
    options = options or ["Yes — proceed", "No — skip", "Stop here"]
    
    if is_interactive():
        return console_prompt(action, options)
    else:
        return telegram_prompt(action, options)
```

### Finding template

```markdown
## [SEVERITY] Finding Title

**Discovered:** [timestamp]
**CVSS:** [score]
**CWE:** [CWE-ID]
**OWASP:** [category]

### Evidence
```
[verbatim tool output — never modified]
```

### Business Impact
[To be completed — enriched by Claude]

### Remediation
**Immediate (24h):** [specific action]
**Short-term (1 week):** [specific action]

### Compliance
NIST: [controls] | PCI: [requirements] | ISO: [clauses]
```

### Handler template

```python
def _h_[ftype](self, f, deep=True):
    """
    [What triggered this] — [what this handler does].
    Chain: [ftype] → [child_ftype] → [grandchild_ftype]
    """
    host = f.extra.get("host", self.host)
    self._register_service(host, "[service]")  # If network service
    
    # Level 1: Confirm the finding
    result = run_silent([...], timeout=10)
    if [not_confirmed]:
        return
    
    # Level 2: Extract value
    loot = run_silent([...], timeout=15)
    self._save_loot(f"[service]_{host}.txt", loot)
    
    # Level 3: Chain
    self._enqueue_child(f, "HIGH", "[child_ftype]",
        f"[Title] — {host}",
        "[Detail]",
        evidence=result[:300],
        extra={"host": host})
    
    # Level 4: Blast radius (if deep=True)
    if deep:
        self._enqueue_child(f, "CRITICAL", "[escalated_ftype]",
            f"[Escalated title] — {host}",
            "[Why this is worse than it looks]",
            extra={"host": host})
```

### Report structure template

```
1. Cover page (target, date, finding counts by severity)
2. Executive summary (plain language, business risk focus)
3. Scope (what was tested, what was not)
4. Findings summary table (ID, severity, title, CVSS)
5. Attack narrative (how findings chain together)
6. Detailed findings (one block per finding)
7. Compliance impact (NIST/PCI/ISO mapping table)
8. Timeline (what happened and when)
9. Appendices (raw tool output if needed)
```

---

## Closing Notes

The method described here is not theoretical. Every step maps directly to a working implementation — the Wintermute penetration testing agent, built using exactly this process.

Version 1 of this blueprint described the method as conceived. Version 2 describes it as built. The differences are instructive:

- The file count doubled (8 → 20)
- The handler count grew by 5× (20 → 106)
- Two entire phases were added (loop-closing, handler ecosystem)
- The learning system, SARIF output, and credential spray ecosystem were not in the original plan
- 289 integration tests exist where 32 were originally written

None of this means the original plan was wrong. It means that building the thing revealed what the thing actually needed to be. The method is sound. The estimate was optimistic.

The key insight remains the same: **expertise is not magic. It is a process.** When you write that process down in enough detail, and give it to an AI that can execute tools and make basic decisions, you get an agent that works.

The hard part is still writing the knowledge base well. That is where most of the value lives.

But the second-hardest part — which version 1 underestimated — is closing the loops. Every finding your system produces should have somewhere to go. When every output is also an input to the next action, you have built an agent. Until then, you have built a better scanner.

Build the knowledge base. Close the loops. The code in between is just plumbing.

---

*The Agentic Automation Blueprint — Matthew Mckee — CC BY-NC 4.0*
*Worked example: github.com/sindecker/wintermute-pentest*
*Version 1.0 → 2.0: From conception to production*
