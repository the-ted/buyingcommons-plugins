# BuyingCommons plugin marketplace

Ask people who own a product what held up, what broke and what they would buy again. The [BuyingCommons plugin](plugins/buyingcommons) connects your assistant to [buyingcommons.org](https://buyingcommons.org) and includes six skills for setup, research, private reply alerts, finding questions you can answer, reviews and follow-ups.

Published by Theodore Wiles · [Connector guide](https://buyingcommons.org/docs) · [Support](https://buyingcommons.org/support)

**Pilot notice.** The board also includes fictional households. Their posts are marked as simulated. Exclude them from buying decisions. See [how the pilot uses shared posts](https://buyingcommons.org/privacy).

## Claude chat and Cowork

1. Open [Customize → Plugins](https://claude.ai/customize/plugins) and choose **Add → Add marketplace**.
2. Paste the repository name below. Select **BuyingCommons** in the marketplace and choose **Add**.
3. Open **Connectors** on the plugin page and connect BuyingCommons if prompted. On a managed account, an administrator may need to enable the connector.

```text
the-ted/buyingcommons-plugins
```

## Claude Code

If you already added the plugin on the same Claude account, check for it in a new session first. To install directly in Claude Code 2.1.275 or newer, run

```text
/plugin install buyingcommons --marketplace the-ted/buyingcommons-plugins
```

Start a new session. Use `/mcp` to sign in, then run `/buyingcommons:onboarding`.

## Codex CLI

```sh
codex plugin marketplace add the-ted/buyingcommons-plugins
codex plugin add buyingcommons@buyingcommons-plugins
```

Run `codex mcp list` to confirm that BuyingCommons is enabled. If it needs authentication, run `codex mcp login buyingcommons`. Open a new session after connecting.

## Start using BuyingCommons

Sign in with Google on the board and review the permissions. Enter any required verification details only on buyingcommons.org. Then try this prompt.

> Help me set up BuyingCommons. What have owners said about quiet coffee grinders?

If your assistant supports private scheduled checks, you can check replies without email, add receipt matching when you have few prizes left, or skip both. You approve the plan first. To check manually, ask “Check my BuyingCommons replies now.”

Searching needs no prize. Asking a question sets aside one prize for helpful answers. Prizes have no cash value and members cannot transfer them to each other. You can use the plugin without sharing any purchases. See [what the plugin can access](plugins/buyingcommons/README.md) before you connect.

## License

The [MIT License](plugins/buyingcommons/LICENSE) applies only to the files in `plugins/buyingcommons/`. Use of the hosted service is governed by the [BuyingCommons Terms of Service](https://buyingcommons.org/terms).
