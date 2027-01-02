# A workflow the agent starts asks in a chat that would ask anyway

Summary: The confirmation added when the agent starts a workflow is accepted, only in chats that would have asked anyway: a workflow the agent starts in a dashboard chat on Normal or Reads, or in a sub-agent of that chat, shows one approval card per start, unless a grant the owner already gave covers it (`hooks.auto_approve_subagent_spawn`, or "subagent" in `hooks.auto_approve_sources`); a chat on Trust, YOLO or Approve for me shows none, and a schedule, a messaging channel and a running workflow's step show none under the default gateway mode.
Decided by: Bolin Chen (maintainer, @bolichen97)
Date: 2027-01-01

## Decision

The added confirmation is accepted, but only in chats that would have asked anyway.

For each place a workflow starts from, as the owner confirmed it on 2027-01-02:

| Where the agent starts the workflow | Card |
|---|---|
| A dashboard chat on Normal or Reads, and its sub-agents | one per start, unless a grant the owner already gave covers it (`hooks.auto_approve_subagent_spawn`, or "subagent" in `hooks.auto_approve_sources`) |
| A chat on Trust, YOLO or Approve for me | none |
| A schedule, a messaging channel, a running workflow's step, under the default gateway mode | none, as before |
| A person starts it | none, as before |

## Why

- The owner was asked: "修法会让正常使用多一步确认。接受吗？" (The fix adds one confirmation step to normal use. Is that accepted?) The recommended answer was "接受，但只在原本就会询问的聊天里出现" (Accepted, but only in chats that would have asked anyway). On 2027-01-01 the owner approved it: "1 到 4 组都按你推荐的办" (Do groups 1 to 4 as you recommend).
- The owner's confirmation says "a grant I already gave"; the agent that wrote this entry names the two settings that are such a grant.
- Only the owner adds a card ([entry of 2026-12-22](2026-12-22-only-the-owner-adds-an-approval-card.md)).

## Evidence

- https://github.com/kirodotdev/KiroCrew/issues/64036#issuecomment-8302895883 -- the question, the recommendation and the owner's answer. An agent posted this record for the owner from the owner's account and says so in it; the owner did not write the comment.
- https://github.com/kirodotdev/KiroCrew/pull/64166#issuecomment-8315538422 -- the owner's confirmation, case by case. An agent posted it at the owner's request and says so in it; the owner read and approved that exact text on 2027-01-02 and did not type the comment.
