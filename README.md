# code-ai-skills

Agent skills for software development work. Each skill is a folder under
[skills/](skills) with a `SKILL.md` that an agent such as Claude Code reads
and follows.

## Skills

| Skill | What it does |
|---|---|
| [owasp-app-security-review](skills/owasp-app-security-review) | Reviews the security of an application project by reading its source, and classifies each finding with OWASP Top 10 and CWE |

## Install

With the [`skills` CLI](https://github.com/vercel-labs/skills), for all your
projects (`-g`):

```bash
npx skills add chipx0r/code-ai-skills --skill owasp-app-security-review -g
```

To see the skills in this repository without installing anything:

```bash
npx skills add chipx0r/code-ai-skills --list
```

Or copy the folder by hand into your agent's skills folder
(`~/.claude/skills/` for Claude Code):

```bash
git clone https://github.com/chipx0r/code-ai-skills.git
cp -r code-ai-skills/skills/owasp-app-security-review ~/.claude/skills/
```

## owasp-app-security-review

A security risk assessment of one application project, done by reading its
code. It works on any stack: web apps, APIs and services. It is a code
review, not a penetration test: nothing is run or exploited.

### What it reviews

- **Authentication and session**: login flow, cookies or tokens, logout,
  lockout and rate limits.
- **Access control**: which role or policy each page and endpoint requires,
  and which ones require nothing.
- **Trust boundaries**: when the project calls a backend whose code is
  available, whether authorization is enforced there or only in the client.
- **Input and output**: injection, XSS, open redirects, CSRF, file upload
  and download, paths built from input.
- **Transport and configuration**: HTTPS, security headers, CORS, error
  detail, secrets in versioned files, code that fails open on errors, and
  logging of security events.
- **Build and deploy**: Dockerfile and compose or manifest files, pinned
  dependencies and where they come from.
- **Availability**: size limits, work done in memory, missing rate limits.

Each finding gives the file and line, why it matters, the OWASP Top 10
(2025) category and the CWE. Severity is qualitative by default.

### Options

| Framework | Adds |
|---|---|
| `default` | OWASP Top 10 (2025) and CWE per finding, qualitative severity |
| `asvs-l1`, `asvs-l2`, `asvs-l3` | Walks the chapters of OWASP ASVS 5.0.0 for that level and reports which requirements were checked, met, not met or not verifiable from code |
| `cvss` | A CVSS 4.0 base vector per finding, with the deployment assumptions behind it. The numeric score is given only when it was computed with a CVSS 4.0 calculator |

### What it does not do

- It does not modify files, run the application, build it or install
  anything.
- It does not write version-control history.
- It does not print the value of a secret it finds: only the file and the
  key name.
- It does not propose or apply fixes until you choose which findings to
  address.
- It does not replace dynamic testing, dependency vulnerability scanning or
  an infrastructure review. The report lists what was not verified.

### Use

Ask the agent, for example:

- "Security review of the project in `src/WebApp`."
- "Review the security of this app against ASVS level 2."

The report is written in the chat, in the language you use with the agent.

For the pending changes of a branch instead of a whole project, use a diff
review such as the `security-review` command of Claude Code.

### Files

| File | Purpose |
|---|---|
| [SKILL.md](skills/owasp-app-security-review/SKILL.md) | The whole skill: inputs, rules, procedure, evidence standard, report format |

## License

MIT — see [LICENSE.md](LICENSE.md).
