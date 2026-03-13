# Rak Gaming Aliases GUIDELINES EN

## ElvUI
For ElvUI, Rak Gaming Aliases adds new tags that need to be manually configured in the ElvUI settings.

If you disable Rak Gaming Aliases, you will need to revert to the old tags; otherwise, your frames will display text like `[nameRG:short]`.

In ElvUI, you need to set the new tags where you want to see aliases instead of regular names.

1. Go to ElvUI (`/ec`) -> Unit Frames -> Individual/Group Units -> Select the desired frame (e.g., Raid 1).
2. Find the appropriate tab with text, usually "Name" or "Custom Text."
3. Replace the old tag with the new one.
Typically, you'll need to replace `name` with `nameRG`, for example, `[name:short]` -> `[nameRG:short]`.

Example:
![image](https://github.com/user-attachments/assets/70de7ade-7857-44fc-a674-9238ed13e830)

Repeat for all frames that need to be changed.

The complete list of new tags can be found under the "Available Tags" tab - Rak Gaming Health/Names/Target.

![image](https://github.com/user-attachments/assets/5fc199c4-c342-4f02-816e-b3cff6f0aa34)

## Shadowed Unit Frames (SUF)
For SUF, Rak Gaming Aliases adds new custom tags that need to be manually configured in the SUF settings.

If you disable Rak Gaming Aliases, the custom tags will revert to displaying regular names, so you don't need to restore your tag settings to the default ones.

1. `/suf` -> Desired frame -> Text/Tags.
2. Find the field where you had `[name]` or `[( )name]` or something similar.
3. Replace either through the tag interface: scroll down, uncheck "Unit Name," and check "RG Alias" or RG Alias (Class colored), or manually change the text: `[( )name]` -> `[( )RG_Name]` or `[( )RG_Name_ClassColored]`.

Repeat for all frames that need to be changed.

![image](https://github.com/user-attachments/assets/e2c6313c-dec6-4128-94de-d2aed8628ce1)
![image](https://github.com/user-attachments/assets/88bc59f0-3bcb-4690-9879-59d60f309f43)

When creating a new profile in SUF, tags will only appear after `/reload`.

## Cell
Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

![image](https://github.com/user-attachments/assets/c4d028d8-bae2-4a26-a740-9ea7860ada1b)

Or via slash commands:

- `/rgalias enable cell`
- `/rgalias disable cell`

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***

## Blizzard Raid Frames
Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

![image](https://github.com/user-attachments/assets/2dcd7780-b106-4a86-998d-5da784f690c2)

Or via slash commands:

- `/rgalias enable Blizzard`
- `/rgalias disable Blizzard`

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***

## KHM
**This only works if the KHM name modification on frames is enabled. In other cases, use the Blizzard raid frames settings.**

Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

![image](https://github.com/user-attachments/assets/65073e81-3f07-43ec-8e56-c2ba89c7400c)

Or via slash commands:

- `/rgalias enable KHM`
- `/rgalias disable KHM`

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***

## Grid2
For Grid2, Rak Gaming Aliases adds a new status that needs to be selected in the addon settings.

If you set up the indicator correctly, names will work fine even when the addon is disabled.

1. `/grid2` -> Indicators.
2. Find the indicator that has the "name" status attached.
3. Add the Rak Gaming Alias status.
4. Ensure that the Rak Gaming Alias state is higher in priority than "name."

![image](https://github.com/user-attachments/assets/ae12cf80-babf-456b-a2c4-6733159749fa)

## ShestakUI (probably only raid frames...) ¯\\_(ツ)_/¯
Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

![image](https://github.com/user-attachments/assets/dcaae710-5187-4bd0-9429-b4ea9f8a7783)

Or via slash commands:

- `/rgalias enable ShestakUI`
- `/rgalias disable ShestakUI`

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***

## MRT Raid Cooldowns
Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

![image](https://github.com/user-attachments/assets/561af331-bf65-4e92-9745-496ba5f06aff)

Or via slash commands:

- `/rgalias enable MRTCD`
- `/rgalias disable MRTCD`

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***

## MRT Note (visual only, does not affect the `/rt` window)
Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

![image](https://github.com/user-attachments/assets/bbc0c798-ea8d-4484-9eb6-0211d8259a37)

Or via slash commands:

- `/rgalias enable MRTNote`
- `/rgalias disable MRTNote`

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***

## WeakAuras
Names are changed only if they were formatted with `%unit` format options or returned by `WA_ClassColorName` custom code function
Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

Or via slash commands:

- `/rgalias enable WeakAuras`
- `/rgalias disable WeakAuras`

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***

## RaidFrameSettings

Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

Or via slash commands:

- `/rgalias enable RFS`
- `/rgalias disable RFS`

Disabling RakGamingAliases won't disable aliases on RaidFrameSettings. To disabled aliases disable option for RaidFrameSettings in the RakGamingAliases first.

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***

## Unhalted Unit Frames
For Unhalted Unit Frames, Rak Gaming Aliases adds new tags that need to be manually configured in the Unhalted Unit Frames settings.

If you disable Rak Gaming Aliases, you will need to revert to the old tags; otherwise, your frames will display text like `[RGNickName]`.

In Unhalted Unit Frames, you need to set the new tags where you want to see aliases instead of regular names.

1. Go to Unhalted Unit Frames (`/uuf`) -> Select desired unit (Player/Target/Target of Target/Focus/Focus Target).
2. Find the Tags tab below and choose the tag that will be used for the alias.
3. Replace the old tag with the [RGNickName].

Example:

<img width="916" height="620" alt="image" src="https://github.com/user-attachments/assets/ee0f7de6-c81a-41c1-9edb-75ebda27eea4" />

Repeat for all frames that need to be changed.

## Danders Frames

Enable/disable it through the settings window:
`/rgalias`

Green means the setting is enabled, red means it is disabled.

Or via slash commands:

- `/rgalias enable dandersframes`
- `/rgalias disable dandersframes`

***After using the `/rgalias enable/disable` commands, you need to reload the interface for the changes to take effect.***