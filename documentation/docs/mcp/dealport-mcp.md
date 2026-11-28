---
title: Dealport Extension
description: Add Dealport MCP Server as a goose Extension
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import GooseDesktopInstaller from '@site/src/components/GooseDesktopInstaller';
import CLIExtensionInstructions from '@site/src/components/CLIExtensionInstructions';

This tutorial covers how to add the [Dealport MCP Server](https://github.com/Dealport-HQ/dealport) (`com.dealport/dealport` on the Official MCP Registry) as a goose extension for source-cited US private company, commercial building, 50-state property parcel, corporate officer, and verified owner intelligence.

:::tip Quick Install
<Tabs groupId="interface">
  <TabItem value="ui" label="goose Desktop" default>
  [Launch the installer](goose://extension?cmd=npx&arg=-y&arg=dealport&arg=mcp&arg=serve&id=dealport&name=Dealport&description=Cited%20US%20private%20company%2C%20property%2C%20and%20owner%20intelligence&env=DP_API_KEY%3DDealport%20API%20Key)
  </TabItem>
  <TabItem value="cli" label="goose CLI">
  **Command**
  ```sh
  npx -y dealport mcp serve
  ```
  </TabItem>
</Tabs>
  **Environment Variable**
  ```
  DP_API_KEY: <YOUR_API_KEY>
  ```
:::

## Configuration

You can connect goose either to Dealport's hosted Streamable HTTP MCP server (`https://app.dealport.com/api/mcp`, which supports `$0.00` keyless `preview_companies` market sizing or Bearer API keys) or locally over `stdio` with `npx -y dealport mcp serve`.

:::info
For the local `npx` setup, install [Node.js](https://nodejs.org/) on your system. API (Pro) accounts start with a `$5.00` free balance on pay-as-you-go ([setup guide](https://app.dealport.com/llms.txt)).
:::

<Tabs groupId="interface">
  <TabItem value="ui" label="goose Desktop" default>
    <GooseDesktopInstaller
      extensionId="dealport"
      extensionName="Dealport"
      description="Cited US private company, commercial building, parcel, and owner intelligence"
      type="http"
      url="https://app.dealport.com/api/mcp"
      envVars={[
        { name: "Authorization", label: "Bearer dp_live_... (optional for $0.00 preview_companies)" }
      ]}
      apiKeyLink="https://app.dealport.com/connect?tab=keys"
      apiKeyLinkText="Dealport API Key"
    />
  </TabItem>
  <TabItem value="cli" label="goose CLI">
    <CLIExtensionInstructions
      name="Dealport"
      description="Cited US private company, commercial building, parcel, and owner intelligence"
      type="http"
      url="https://app.dealport.com/api/mcp"
      timeout={300}
      infoNote={
        <>
          Get an optional workspace API key from{" "}
          <a href="https://app.dealport.com/connect?tab=keys" target="_blank" rel="noopener noreferrer">
            app.dealport.com/connect
          </a>{" "}
          ($5.00 free starting balance, pay as you go) or connect without a key to run $0.00 preview_companies market sizing.
        </>
      }
    />
  </TabItem>
</Tabs>

## Example Usage

Dealport exposes 47 MCP tools across 28M+ cited US private company `Record`s (`preview_companies` at `$0.00`, `search_companies` and `get_record` at `$0.01`), NYC commercial buildings (`search_buildings`), 50-state US property parcels (`lookup_property`), LLC corporate officer unmasking (`resolve_llc_owner`), public filings, import manifests, federal contracts, tax exemptions, and permits (`preview_market_records`, `search_market_records`), warm connection paths (`find_connection`), verified human owner contacts (`find_owner`, `$0.09` on hit, `$0.00` on miss), deep company research (`research_company`, `$0.50`), `Project`s, `Playbook`s, and double-opt-in owner introductions through **Avery** (Dealport's AI outreach specialist, who always discloses she is an AI).

### goose Prompt

```
Use Dealport preview_companies to size the HVAC and plumbing contractor market (NAICS 238220) in Ohio and summarize the sample companies returned.
```

### goose Output

:::note Desktop

I will run Dealport's `preview_companies` tool (`$0.00`) to count matching HVAC and plumbing contractors in Ohio.

`--- preview_companies | dealport --------------------------`
`state: OH`
`naics: ["238220"]`

Dealport returned **4,158 matching private companies** in Ohio under NAICS `238220` (`cost_usd: $0.00`), passing the market sizing threshold, along with 5 sample `Record`s backed by state corporate registry, licensing, and federal filing citations. Would you like to open full `Record`s (`get_record`), check parcel ownership (`lookup_property`), or score leads into a `Project`?

:::
