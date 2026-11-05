# Knowledge Pack: Local LLM Constraints

## Hardware Profile

- **GPU**: NVIDIA GeForce RTX 3090
- **VRAM**: 24 GB GDDR6X
- **Model**: Qwen3.6 (35B parameters)

## Memory Budget Analysis

### Quantization Requirements for 35B Models

| Quantization | VRAM Required | Context Window Est. | Quality Impact |
|-------------|--------------|---------------------|----------------|
| FP16 (~2 bytes/param) | ~70 GB | N/A - Cannot run | None |
| INT8 | ~35-40 GB | Limited | Moderate loss |
| INT4 (GPTQ/AWQ) | ~20-24 GB | ~4K-8K tokens | Acceptable for engineering |

### Practical Constraints

1. **Model takes ~16-20 GB at INT4**, leaving 4-8 GB for context
2. **Effective context window**: ~4K-8K tokens of actual reasoning capacity after model weights load
3. **Batch processing required**: Cannot hold entire codebase in context
4. **State must be explicit**: LLM will not remember across long sessions

## Failure Modes Specific to 35B Local Models

### High Risk (Will Fail)

1. **Large file editing**: Files >200 lines exceed practical context budget
2. **Multi-repo refactoring**: Cannot maintain consistency across >5 files in one pass
3. **Long dependency chains**: 4+ phase dependencies lose fidelity
4. **Implicit state tracking**: "Remember to also check X later" fails reliably
5. **Complex architectural decisions**: Requires >8K context of constraints and requirements

### Medium Risk (Intermittent Failure)

6. **Requirements traceability**: May drop 1-2 requirements from a list of 6+
7. **Comprehensive testing**: Test coverage for complex scenarios is inconsistent
8. **Documentation consistency**: Cross-references may break in large docs

### Low Risk (Generally Works)

9. **Single-file refactoring**: Within-context changes succeed >90%
10. **Focused code generation**: New files <200 lines succeed >95%
11. **Explanation/analysis of small scope**: Context window sufficient
12. **Incremental improvements**: Small changes are reliable

## Mitigation Strategies Implemented in This Marketplace

| Constraint | Marketplace Solution | Agent/Skill |
|-----------|---------------------|-------------|
| Context overflow | Chunk all tasks before processing | SKL-001, AGT-001 |
| Lost state | Explicit checkpoint files between phases | SKL-002, AGT-003 |
| Dropped requirements | Requirements traceability matrix | AGT-007, TPL-003 |
| Inconsistent refactoring | Diff-based phased editing | AGT-004, SKL-004 |
| Missing validation | Gate before proceeding | AGT-005 |
| Scope misunderstanding | Pre-task impact analysis | AGT-006 |

## Recommended Operating Parameters

```yaml
max_files_per_task: 5
max_lines_per_file_edit: 200
max_checkpoints_per_large_task: 10
min_checkpoint_frequency: "every 3 phases"
max_dependency_chain_depth: 3
require_explicit_state_transfer: true
mandatory_validation_before_proceed: true
```
