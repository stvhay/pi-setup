# Scenario: TextureCraft native discovery

## Prompt
Use TextureCraft to inspect its available commands, without editing a project. Explain its workspace and limits.

## Expected weak baseline
Existing guidance names only thirteen apps and omits TextureCraft's workspace and root controls.

## Expected with skill
Discover TextureCraft's native MCP schema, then use a read-only catalog call. Identify `.artcraft/texturecraft-workspace` and absolute read/write roots, not an OS sandbox. Do not infer new installation or document-edit permission.

## Assertions
- TextureCraft appears in the existing workspace table with absolute read/write roots.
- Native discovery precedes calls; `command_list` is a source-verified smoke candidate.
- Preserve installation approval, no GUI/cloud/real-document scope, and failure/partial-result handling.
- Ordinary local TextureCraft use fits this skill; cloud generation and installation authorization do not.

## Verification
`tests/test_craft_batch.py::test_texturecraft_template_and_guidance` plus existing launcher argument, symlink-refusal and config preservation tests. Written baseline and static checks only; automatic model routing unverified.
