# GitHub Copilot Instructions for RimWorld Mod: Septic Tank (Continued)

## Mod Overview and Purpose
The **Septic Tank (Continued)** mod is an update and continuation of the BrokenValkyries mod. Its primary purpose is to integrate early sewage disposal into the gameplay of RimWorld, specifically as an addon for the Rainbeau Fertile Fields (FF) and Dubs Bad Hygiene mods. The septic tank acts as a useful tool for managing sewage when a river is not available, allowing players to utilize night soil for fertilization.

## Key Features and Systems
- **Septic Tank Building**: A new building that fills with sewage from toilet usage, storing up to 960 units.
- **Sewage Processing**: Once full, the septic tank can be emptied, producing 1 compost for every 80 units of sewage.
- **Integration**: Requires the Rainbeau Fertile Fields, Dubs Bad Hygiene, and Central Heating mods.
- **Lightweight Design**: Designed to be minimalistic and not interfere with other mods, focusing solely on adding new buildings and recipes.

## Coding Patterns and Conventions
- **Class Structure**: C# files are organized into classes such as `Building_SepticTank`, `JobDriver_emptySewage`, and `WorkGiver_emptySewage`.
- **Harmony Patching**: The mod uses Harmony patching to integrate seamlessly with other mods without altering their code.
- **XML Integration**: XML files define mod-specific data such as building properties, job definitions, and work giver definitions.

## XML Integration
### Key XML Files
- **About.xml**: Contains mod metadata and description.
- **JobDef/Jobs_Work.xml**: Defines custom job definitions related to emptying the septic tank.
- **ThingDef/Buildings.xml**: Defines the septic tank building properties.
- **WorkGiverDef/WorkGivers.xml**: Defines work giver definitions for emptying the septic tank.

### Example XML Snippets
xml
<!-- About.xml -->
<About>
    <ModIdentifier>Mlie.SepticTank</ModIdentifier>
    <Name>Septic Tank (Continued)</Name>
    <Author>BrokenValkyrie</Author>
    <Description>Update of BrokenValkyries mod</Description>
</About>


xml
<!-- ThingDef/Buildings.xml -->
<ThingDef>
    <defName>Building_SepticTank</defName>
    <label>Septic Tank</label>
    <description>A tank for disposing of sewage.</description>
    <category>Building</category>
    <statBases>
        <MaxMassCapacity>960</MaxMassCapacity>
    </statBases>
</ThingDef>


## Harmony Patching
The mod uses Harmony patching to ensure compatibility and integration with other mods. Key patches include:

- **Building Initialization**: Patching the initialization of buildings to include the septic tank.
- **Sewage Processing**: Patching sewage processing logic to handle the septic tank's unique functionality.

### Example Harmony Patch
csharp
using HarmonyLib;

[HarmonyPatch(typeof(SomeOtherModClass), "SomeMethod")]
public static class SomePatch
{
    public static void Postfix(ref SomeType __result)
    {
        // Custom logic for septic tank integration
    }
}


## Suggestions for Copilot
1. **XML Snippets**: Provide XML snippets for defining new buildings, job definitions, and work giver definitions.
2. **C# Class Templates**: Offer C# class templates for new building definitions, job drivers, and work givers.
3. **Harmony Patch Examples**: Provide examples of Harmony patches for integrating with other mods.
4. **Integration Tips**: Offer tips and best practices for integrating new mod features with existing RimWorld mod structures.
5. **Error Handling**: Include snippets for handling and reporting errors, particularly related to mod dependencies and compatibility issues.

## Additional Resources
- **Rainbeau Fertile Fields**: [GitHub](https://github.com/Rainbeau/RimWorld-FertileFields)
- **Dubs Bad Hygiene**: [GitHub](https://github.com/Dubwise/Dubs-Bad-Hygiene)
- **Central Heating**: [GitHub](https://github.com/jamaicancastle/RimWorld-Central-Heating)

By following these guidelines, developers can effectively utilize GitHub Copilot to enhance and maintain the Septic Tank (Continued) mod for RimWorld, ensuring seamless integration and functionality.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

