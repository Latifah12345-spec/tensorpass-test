# AI Wallet test report

**By:** Latifah (Support Specialist applicant)
**Date:** 29 December 2026
**Tested with:** Firefox, ChatGPT (GPT-6-Luna), Windows, AI Wallet 0.2.4

## What I tested

| Test | What happened |
|---|---|
| Connect ChatGPT | Worked, after fixing a sign-in setting |
| Ask a question on tensorpass.app | Worked |
| Ask while the wallet was locked | No answer until I unlocked it; the answer then arrived |
| Remove the site's access, then ask again | Worked: it asked me to approve again |

## Issue 1: Android is missing from an answer

- **I asked:** "which browsers does AI wallet support"
- **I got:** desktop browsers, iPhone, iPad and Mac
- **I expected:** Android too, as the documentation lists it
- **Why it matters:** Android users may think they cannot use it
- **Fix:** include Android in the chat's answer
- **Already Reported:** https://github.com/GimGyumin/Luma-Music

![The chat answer](chat-answer.png)

## Issue 2: ChatGPT sign-in was blocked

- **What happened:** "Continue" was disabled until device code sign-in was enabled. The error mentioned a `codex login` command, which was confusing.
- **Already reported:** [#911](https://github.com/tensorpass/aiconnect/issues/911), [#660](https://github.com/tensorpass/aiconnect/issues/660)
- **Fix:** have the wallet explain this setting before sign-in, and how to turn it off afterwards

## Access removal

![Approval requested again](reapproval-prompt.png)
