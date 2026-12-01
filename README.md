# Arcweave Plugin example project
Example demo project which demonstrates the Arcweave > Unreal integration

## Project setup
### 1. Clone or Download the Project
Choose **one** of the two methods below to get the project files.

<details>
<summary> Option A: Using Git (Recommended) </summary>
This is the fastest method as it automatically includes the necessary plugin as a submodule. Run the following command in your terminal:

```bash
git clone --recurse-submodules https://github.com/arcweave/arcweave-unreal-example.git
```
</details>

<details>
<summary>Option B: Manual Download (No Git) </summary>
If you prefer not to use Git, you must download the project and the plugin separately:

1. **Download the Project:** [Download Project ZIP](https://github.com/arcweave/arcweave-unreal-example/archive/refs/heads/main.zip) and unzip it.
2. **Download the Plugin:** [Download Plugin ZIP](https://github.com/arcweave/arcweave-unreal-plugin/archive/refs/heads/main.zip) and unzip it.
3. **Install the Plugin:** Create and move the unzipped plugin folder into the project directory at:  
   `ArcweaveDemo/Plugins/Arcweave`

> [!TIP]
> If the `Plugins` folder doesn't exist yet inside `ArcweaveDemo`, simply create a new folder and name it `Plugins`.
</details>

### 2. Build & Launch

1. **Generate Files:** Right-click `ArcweaveDemo.uproject` → **Generate Visual Studio project files**.
2. **Prerequisites:** Ensure [Visual Studio 2022](https://www.youtube.com/watch?v=8xJRr6Yr_LU) and its C++ dependencies are installed.
3. **Compile:**
   * Open the `.sln` file.
   * Right-click **Games > ArcweaveDemo** and select **Build**.
4. **Open:** Once the build finishes, close Visual Studio and double-click `ArcweaveDemo.uproject`.

## Git submodule tips
The Arcweave plugin is stored in the project as a git submodule.

1. **Initialization:** If you don't see the plugin in the `ArcweaveDemo/Plugins` folder, run the following command to download the plugin files:

   ```bash
   git submodule update --init --recursive
   ```

2. **Detached HEAD:** When you enter a submodule, you are usually in a "Detached HEAD" state. If you make changes there, remember to checkout a branch (like `main`) before committing.

## Important classes
The entire logic, assets, and implementation of this demo are organized and stored in the **Content->ArcweaveDemo** directory. Within this directory, the most crucial class to understand is **WBP_HUD_New**, which is located in **Content\ArcweaveDemo\Widgets**. 
This class provides a comprehensive setup and detailed examples of how to:

- Fetch Data:
Demonstrates the process of retrieving data from the relevant source or API.

- Configure the API Token:
In plugin v3.0.0, enter the token under **Project Settings > Plugins > Arcweave API Token**. It is saved per user in `Saved/Arcweave/APIToken.txt`; the `ARCWEAVE_API_KEY` environment variable overrides it. Packaged games no longer read the token from project config. Do not ship a workspace API key in a game.

- Extract Data:
Shows how to extract and process the data once it has been fetched.

- Transpile Elements, Objects, Conditions, etc.:
Provides examples and guidance on how to transpile various elements, objects, and conditions as required.

By exploring the **WBP_HUD_New** class and its implementations, you will gain valuable insights into the project's logic and workflow, serving as a practical guide for your own implementations.

## Data Collection Methods
There are two primary methods for collecting data:

**Web API:** This involves fetching data directly from the Arcweave Web API.

**JSON Import:** For this method, you'll need to import a JSON file from your Arcweave project. Ensure that the JSON file, along with all required assets, is placed in the **Content->ArcweaveExport directory**. If this directory does not exist, you will need to create it.
Also make sure you have enabled to receive data from local JSON in UE Settings > Project Settings > Plugins > Arcweave and you have restarted your UE for the setting to take effect.

## Multiple languages
The icon on the top right of the HUD opens a menu to switch the language of the project at runtime. It uses the languages (locales) of your Arcweave project, so it depends on how the data is collected:

- **JSON Import:** export the project with **all languages**, so the JSON contains the `locales` and `contents` fields. Keep only **one** JSON file in `Content/ArcweaveExport`: the plugin loads the first one it finds, so replace the existing export instead of adding a second file. The language can then be changed at runtime with the menu. If the JSON has a single language, the menu shows a "No locales available" message.
- **Web API:** plugin v3.0.0 supports importing all languages for runtime switching. In UE Settings > Project Settings > Plugins > Arcweave, enable **Use Locale** and set **Locale** to `*`. A specific locale (e.g. `en`, `it`, `fr`) imports only that language. **Fallback To Default Locale** can only be edited once **Use Locale** is enabled. Restart the import to apply these settings.

A few things to know:

- The language chosen with the menu is only kept until the project is imported again, then the language set in the Project Settings is used. It never changes the Project Settings.
- A missing translation uses the base language of the locale as defined in Arcweave when **Fallback To Default Locale** is enabled, otherwise the text is empty.
- Switching to a language the project doesn't have fails and changes nothing: `UpdateContentsWithLocale` returns `false`.
- To react to a change of language (e.g. to refresh the UI), bind to the `OnArcweaveLanguageChanged` event of the Arcweave subsystem.

### The languages of the example project
`Content/ArcweaveExport/project_settings.json` was exported with all languages option, so it can be used to try the language menu. **To use it you must enable "Receive data from local JSON"** in UE Settings > Project Settings > Plugins > Arcweave (`EnableReceiveMethodFromLocalJSON`) and restart Unreal Editor: by default the demo reads the data from the Web API, which also supports runtime language switching when **Use Locale** is enabled and **Locale** is `*`. It contains two languages:

| Language | Code | Notes |
|---|---|---|
| English | `en` | The base language, every text is translated. |
| Greek | `el` | Based on English. All the dialogue lines, choices, titles and component names are translated, except the texts listed below. |

A few Greek texts are left untranslated on purpose, to show how the fallback works. They are all plain text:

- The first line of the Healer, "Greetings traveller, may I help you?". It is the only one you can see in the game: talk to the Healer to compare the two settings of the fallback.

Select the language with the icon on the top right of the HUD, or enable **Use Locale** and set **Locale** to `el` in UE Settings > Project Settings > Plugins > Arcweave (**Locale** and **Fallback To Default Locale** can only be edited once **Use Locale** is enabled).

#### What to expect when changing language
The result for a text that is not translated depends on **Fallback To Default Locale** in the Arcweave settings:

| Fallback To Default Locale | Greek text with a translation | Greek text without a translation |
|---|---|---|
| **Off** | Shown in Greek. | Empty: nothing is shown. |
| **On** | Shown in Greek. | Shown in English, the base language of Greek. |

- With the fallback **on**, switching to Greek gives a Greek dialogue, except the Healer's first line, which stays in English.
- With the fallback **off**, the untranslated texts are blank, so you can see exactly what is missing in a translation: the Healer's first line is empty, while his choices are still shown in Greek. The log shows a warning for each missing element title or content. Missing choice labels and component names are not reported, because they are optional in Arcweave.
- With the fallback **off**, an untranslated choice label becomes empty. This demo checks the localized `Connection.Label` before calling `TranspileConnectionLabel`, so it skips that choice; if none of the element's choices has a label, it adds a single **Next** button. The plugin's `TranspileConnectionLabel` can resolve an empty label to a later label, the target element's title or content, or `[ Empty element ]`, but the demo's initial empty-label check prevents that fallback from running for skipped choices.
- Switching back to English always shows every text.
- The fallback only follows the base language set in Arcweave. A text is never taken from an unrelated language.
