# Claude Cortex

Proactive autonomous agency system for Claude Code that transforms it from a reactive assistant to a proactive autonomous partner.

## Architecture

The system uses an **additive scaffolding architecture** where each layer builds on the foundations below:

```
Layer 5: LEARNING        ← Feedback loops, preference learning
Layer 4: DELIVERY        ← Slack, dashboard, briefings
Layer 3: VALIDATION      ← TVE integration, confidence scoring
Layer 2: ANALYSIS        ← Pattern detection, anomaly detection
Layer 1: DATA COLLECTION ← Sensors, monitors, state tracking
Layer 0: CORE            ← Base classes, config, utilities
```

## Directory Structure

```
~/.claude/proactive/
├── core/               # Layer 0: Base infrastructure
│   ├── base_sensor.py
│   ├── base_analyzer.py
│   ├── base_validator.py
│   ├── base_delivery.py
│   ├── config.py
│   ├── state_manager.py
│   └── utils/
├── sensors/            # Layer 1: Data collection
├── analyzers/          # Layer 2: Analysis modules
├── validators/         # Layer 3: Validation
├── delivery/           # Layer 4: Output channels
├── learning/           # Layer 5: Feedback & learning
├── state/              # Persistent state files
└── config.yaml         # Main configuration
```

## Capability Domains

1. **Pipeline Health** - Monitor deal conversions, unclaimed leads, velocity
2. **Team Performance** - Track ramp-up, coaching moments, quota risk
3. **External Intelligence** - Weather impact, market signals, news
4. **Process Optimization** - Handoff delays, bottlenecks, coverage gaps

## Integration

- **Daemon Integration**: Scheduled tasks via `~/.claude/daemon/`
- **Memory Integration**: Insights stored in infinite memory system
- **Slack Integration**: Real-time alerts and digests
- **TVE Integration**: Thinking Validation Engine for validation

## Usage

The system runs autonomously via daemon scheduler. Manual invocation:

```bash
# Run pipeline monitoring cycle
python -m proactive.run --cycle pipeline

# Generate daily digest
python -m proactive.run --digest

# Check system health
python -m proactive.run --health
```

## Configuration

Edit `~/.claude/proactive/config.yaml` to customize:
- Sensor intervals
- Alert thresholds
- Delivery preferences
- Business hours

## Development

Use git worktrees for parallel development:

```bash
# Create domain worktree
git worktree add -b domain/pipeline ../claude-cortex-domain-pipeline
```

Each worktree has `CONTEXT.md` for session continuity.
