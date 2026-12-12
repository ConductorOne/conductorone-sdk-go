# ClaudeMCPHookOutput

ClaudeMCPHookOutput is returned only when a pre-tool check denies the call.


## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `HookEventName`                                            | `*string`                                                  | :heavy_minus_sign:                                         | Claude Code hook event name, PreToolUse.                   |
| `PermissionDecision`                                       | `*string`                                                  | :heavy_minus_sign:                                         | Claude Code permission decision, deny.                     |
| `PermissionDecisionReason`                                 | `*string`                                                  | :heavy_minus_sign:                                         | Safe reason for the denial, with a C1 link when available. |