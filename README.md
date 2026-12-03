# HelloHop agent skill

An [Agent Skills](https://agentskills.io) skill that teaches coding agents how to
use HelloHop, an independent WhatsApp API for developers, through its REST API and MCP server: reading and sending messages,
webhooks, groups, communities and contacts.

## Install

```sh
npx skills add socialgroundco/hellohop-agent-skill
```

Get a free sandbox token at [hellohop.app](https://hellohop.app?utm_source=github&utm_medium=docs&utm_campaign=hellohop-agent-skill).
Paid numbers are $25 per number per month, with the number checker included.

## Contents

- `hellohop/SKILL.md`: the skill entry point.
- `hellohop/references/`: seven reference files (start here, addresses, send once,
  receive, reply bot, pacing, errors).

Tables between `BEGIN GENERATED` and `END GENERATED` markers are generated from
the HelloHop API definition upstream. Please do not edit them by hand.

## License

MIT. See [LICENSE](LICENSE).
