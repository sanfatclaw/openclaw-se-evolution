# OpenClaw Self-Evolution

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/kimpasser/openclaw-se-evolution)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-skill-orange.svg)]()

> 🧬 **Continuous Evolution, Learn by Doing, Document Everything**
>
> A standardized methodology for OpenClaw agents to continuously self-improve

**Chinese Name**: 技能進化 (Jìnéng Jìnhuà)  
**English Name**: OpenClaw Self-Evolution  
**Version**: 1.0.0

---

## 🌍 Language Versions

- [简体中文 (Simplified Chinese)](README.zh.md)
- [繁體中文 (Traditional Chinese)](README.zh.md) ⬅️ Current
- [English](README.md) ⬅️ You are here

---

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
- [Integration](#integration)
- [Contributing](#contributing)

---

## Introduction

### What is Self-Evolution?

Self-Evolution is a **continuous self-improvement methodology** designed specifically for OpenClaw Agents. In a world of rapid iteration, systems that don't continuously optimize will gradually fall behind. This skill provides a structured framework to help your Agent continuously improve its skills, documentation, configuration, and security.

### The Problem

When managing OpenClaw systems, we often encounter:

| Problem | Consequence |
|---------|-------------|
| Repeatedly handling similar issues | Wasted time, low efficiency |
| Ambiguous configuration leading to errors | System instability, difficult debugging |
| Time-consuming manual operations | Human resources wasted on repetitive labor |
| System bottlenecks hard to detect | Performance issues accumulate |
| Security vulnerability risks | Potential security threats |

### The Solution

Self-Evolution methodology systematically solves these problems by establishing a **continuous improvement cycle** that transforms your Agent into a self-perfecting intelligent system.

---

## Features

### 🎯 Structured Iteration Process
- **4-Step Standard Flow**: Diagnose → Analyze → Improve → Log
- Clear objectives and outputs for each step
- Ensure every iteration delivers tangible improvements

### 📊 5 Optimization Directions
1. **Documentation** - Ensure knowledge transfer and usability
2. **Skills** - Standardize repetitive workflows
3. **Scripts** - Automate manual operations
4. **Configuration** - Improve system performance and stability
5. **Security** - Reduce security risks

### 📝 Complete Template System
- Diagnosis Template - Systematically collect current status
- Improvement Log Template - Record improvement process
- Summary Template - Periodic review
- Checklists - Ensure quality without omissions

### 🔧 Practical Tool Integration
- Seamless integration with 10+ existing OpenClaw skills
- Concrete execution guides and commands
- Solutions for common problems

---

## Installation

### Method 1: Direct Clone (Recommended)

```bash
# Navigate to OpenClaw skills directory
cd ~/.openclaw/skills

# Clone the repository
git clone https://github.com/kimpasser/openclaw-se-evolution.git

# Rename to standard format
mv openclaw-se-evolution self-evolution-process
```

### Method 2: Manual Installation

1. Download the latest release archive
2. Extract to `~/.openclaw/skills/self-evolution-process/`
3. Verify directory structure is complete

### Verify Installation

```bash
# Check if skill is recognized
openclaw skills list | grep self-evolution

# Or test in conversation:
# "Start a SE iteration"
```

---

## Quick Start

### 1. Environment Preparation

Ensure your OpenClaw Agent has these base skills configured:
- `system-monitor` - System monitoring
- `config-manager` - Configuration management
- `log-analyzer` - Log analysis (optional but recommended)

### 2. Start Your First Iteration

```bash
# Create iteration log directory
mkdir -p memory/se-evolution

# Copy diagnosis template
cp ~/.openclaw/skills/self-evolution-process/templates/diagnosis-template.md \
   memory/se-evolution/diagnosis-$(date +%Y%m%d).md
```

### 3. Execute the Standard Process

**Step 1: Diagnose (20% time)**
- Execute system health check
- Review error logs
- Assess skill coverage

**Step 2: Analyze (20% time)**
- Categorize problem priorities
- Identify recurring patterns
- Create improvement plan

**Step 3: Improve (50% time)**
- Execute specific optimizations
- Create/update skills
- Improve documentation

**Step 4: Log (10% time)**
- Record improvement log
- Update related documentation
- Summarize experience

### 4. Common Commands

```markdown
# Start SE iteration
"Start a SE iteration" / "Launch self-evolution process"

# Plan N iterations
"Plan 5 SE iterations" / "Schedule 2 weeks of evolution cycles"

# Check progress
"View SE evolution progress" / "Summarize recent improvements"
```

---

## Usage Examples

### Example 1: Single Iteration (2-4 hours)

**Scenario**: System has been sluggish recently, want targeted optimization

```markdown
User: Start a SE iteration, focus on performance optimization

Agent:
1. [Diagnose] Execute system-monitor check
   - Found Gateway memory usage too high (85%)
   - Found 3 recurring error log patterns

2. [Analyze] Problem categorization
   - Critical: Gateway memory issue
   - Important: Error handling automation

3. [Improve]
   - Optimize Gateway configuration
   - Create error-handler skill

4. [Log]
   - Save to memory/se-improvement-20260318.md
   - Update MEMORY.md with experience
```

See [examples/example-iteration-1.md](examples/example-iteration-1.md) for full details.

### Example 2: Multi-Cycle Planning (1 month)

**Scenario**: New project launch, want to systematically build comprehensive agent configuration

```markdown
User: Plan 12 SE iterations to build complete skill library for new project

Agent:
Week 1: Core Infrastructure
  - Iteration 1-3: System monitoring and alerting
  
Week 2: Automation and Monitoring
  - Iteration 4-6: Script repetitive operations
  - Iteration 7-8: Monitoring and alerting system
  
[Continue planning...]
```

See [examples/example-summary.md](examples/example-summary.md) for full details.

---

## Integration

Self-Evolution is a methodology framework that coordinates with other specialized skills:

| SE Stage | Skills Used | Purpose |
|----------|-------------|---------|
| Diagnose | system-monitor, log-analyzer, security-audit | Collect system status |
| Analyze | config-manager, error-handler | Analyze root causes |
| Improve | skill-creator, doc-helper, code-review | Implement improvements |
| Log | doc-helper, backup-manager | Record and backup |

### Collaboration Example

```
User: Start SE iteration
    ↓
Agent invokes self-evolution-process (this skill)
    ↓
Identify need to optimize Gateway performance
    ↓
Invoke gateway-monitor to collect data
    ↓
Invoke config-manager to optimize configuration
    ↓
Use doc-helper to update documentation
    ↓
Record to improvement-log
```

---

## Project Structure

```
openclaw-se-evolution/
├── README.md              # This file
├── README.zh.md           # Chinese version
├── skill.json             # Skill configuration
├── SKILL.md               # Complete documentation
├── CHANGELOG.md           # Version history
├── LICENSE                # MIT License
├── templates/             # Template files
│   ├── diagnosis-template.md
│   ├── improvement-log-template.md
│   └── summary-template.md
├── checklists/            # Checklists
│   ├── pre-evolution-checklist.md
│   └── post-evolution-checklist.md
└── examples/              # Usage examples
    ├── example-iteration-1.md
    └── example-summary.md
```

---

## Contributing

Contributions welcome! Whether bug fixes, new features, or documentation improvements.

### How to Contribute

1. **Fork this repository**
2. **Create feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit changes**: `git commit -m 'Add amazing feature'`
4. **Push branch**: `git push origin feature/amazing-feature`
5. **Create Pull Request**

### Contribution Guidelines

- **Documentation**: Maintain consistency with existing style
- **Templates**: Ensure practicality and completeness
- **Examples**: Real scenarios with clear steps
- **Code**: Follow OpenClaw skill conventions

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md)

---

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file

---

## Acknowledgments

- Thanks to the OpenClaw team for the excellent platform
- Thanks to all contributors and users for feedback
- Special thanks to Kim Passer and Lemon for continuous improvement

---

<p align="center">
  🍋 <em>Continuous Evolution, Never Stop</em> 🍋
</p>

---

**Related Skills**: [skill-creator](../skill-creator/) | [system-monitor](../system-monitor/) | [config-manager](../config-manager/)

**Documentation**: [SKILL.md](SKILL.md) | [CHANGELOG.md](CHANGELOG.md)
