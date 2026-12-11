# DREEM for Claude Code

Estimate the selling price or rent of a Czech property and work with your existing DREEM account.
Published by **This is DREEM s.r.o.**.

## Install

With an up-to-date Claude Code, run:

```sh
claude plugin install dreem --marketplace https://www.dreem.cz/agent-plugin/claude-marketplace.json
```

You can also install from this repository:

```sh
claude plugin install dreem --marketplace this-is-dreem/dreem-claude-code
```

Restart Claude Code, then start with `/dreem:pripojit`.
Use `/mcp` to connect an existing DREEM account when you want to work with private information.
Claude Code itself requires a supported paid Claude plan or API access.

## What you can do

- Prepare a property estimate without a DREEM account or sign-in. A phone number is required;
  email is optional unless you choose email delivery. SMS is the default.
- Review the details before asking the assistant to submit an estimate. Preparation does not order a calculation.
- Connect your existing DREEM account to review your sale, valuations, offers, viewings, tasks and documents.
- Explicitly enable changes and ask for supported actions. Signing contracts and making payments are not supported.

Try: “Chci prodat byt v Brně. Pomoz mi připravit odhad. Zatím nic neodesílej.”

Installing the plugin, requesting an estimate or signing in does not create a DREEM client account.
Never paste passwords, login codes or access tokens into a conversation. Revoke access in the DREEM client portal.

## Updates

```sh
claude plugin update dreem@dreem
```

For a local checkout, run `claude plugin marketplace add ./` and `claude plugin install dreem@dreem`.
For a temporary session, run `claude --plugin-dir .`.

## Links

- [Documentation](https://www.dreem.cz/cs/ai)
- [Support](https://www.dreem.cz/cs/o-nas)
- [Privacy](https://www.dreem.cz/cs/ochrana-osobnich-udaju)
- [Terms](https://www.dreem.cz/cs/podminky-ai)

This repository contains the distributable plugin, not the DREEM application source.
Direct installation and approval in Anthropic's public directory are separate distribution steps.

## License

The skills and JSON configuration files are licensed under MIT; see [LICENSE](LICENSE).
The DREEM logo and brand assets are excluded. This license does not apply to the private DREEM backend.
