# Shopping cart Copilot kit

Shared custom agents and skills for the shopping cart UI and API repositories.
This repository replaces the "agents and skills" folder of a VS Code multi-root workspace.
It is published as a Copilot plugin marketplace.

## Contents

```text
.github/plugin/marketplace.json         Marketplace catalogue (name: shopping-cart-kit)
plugins/shopping-cart-delivery/
  plugin.json                           Agent Plugins 1.0 manifest
  skills/api-contract-check/SKILL.md
  skills/integration-test-plan/SKILL.md
  com.github.copilot/agents/
    frontend-implementer.agent.md
    backend-implementer.agent.md
    integration-tester.agent.md
examples/consuming-repo/.github/copilot/settings.json
                                        Repository default for the UI and API repositories
```

## Use it

- **GitHub Copilot app:** **Customize** > marketplace settings > add `brenda-campbell/shopping-cart-copilot-kit`, then install `shopping-cart-delivery`.
- **Copilot CLI:** `copilot plugin marketplace add brenda-campbell/shopping-cart-copilot-kit` then `copilot plugin install shopping-cart-delivery@shopping-cart-kit`.
- **Whole team:** a team maintainer adds the marketplace and plugin under **Teams > [team] > Customize Copilot**.
- **Per repository:** commit `.github/copilot/settings.json` to the UI and API repositories. See `examples/consuming-repo/.github/copilot/settings.json`.

## Contribute

Open a pull request that changes an agent or skill, and bump `version` in `plugin.json` and `marketplace.json`.
Engineers receive the change when they update the plugin.
