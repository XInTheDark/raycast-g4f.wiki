Raycast-g4f supports integration with 
* the gpt4free project: https://github.com/xtekky/gpt4free. This lets you use various GPT providers for free.
* the Ollama project: https://ollama.com. This lets you run models locally.
* any custom OpenAI-compatible API. You can also bring your own API Key and JSON config.

You can host your own gpt4free and Ollama APIs locally, and connect them to the extension. This opens up many possibilities, allowing for a great variety of up-to-date providers.

## Getting started: gpt4free

### Installation
The recommended way to install gpt4free is via pip:
```
pip install -U g4f
```
or
```
python3 -m pip install -U g4f
```

You can verify that the installation works correctly, by running
```
g4f api
```
in the terminal. The result should be similar to this:
```
Starting server... [g4f v-0.3.2.0]
INFO:     Started server process [28382]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:1337 (Press CTRL+C to quit)
```

> [!NOTE]
> Updating the g4f API is the responsibility of the user. It keeps the API and provider functionalities up-to-date.
> To update, simply run the installation commands again: `pip install -U g4f` or `python3 -m pip install -U g4f`.


### Configuration
The next step is to integrate gpt4free in raycast-g4f! Follow these instructions:
1. Run `which g4f` in the terminal. It should output a file path. Copy the entire output. _As an example,_ it outputs `/opt/homebrew/bin/g4f` for me.
2. Run `g4f api` in the terminal, if you haven't already done so.
3. Run the "Manage Custom APIs" command in Raycast.
4. Paste the the path you just copied into the box labelled "G4F Executable Path".
5. [OPTIONAL] Select your preferred model from the dropdown. **Note that many models are non-functional, and the default model has the highest chance of working.** You can see the full model list in [the project homepage](https://github.com/xtekky/gpt4free/blob/main/README.md).
6. [OPTIONAL] Enter your preferred provider. This forces the API to use the specified provider, even if it's unavailable or non-functional.

> [!NOTE]
> The model list only loads when the gpt4free API is running.
> It's also not recommended to manually specify the provider.

### Usage
To use the API in AI Chat, simply select **"GPT4Free Local API"** in the providers dropdown.

Similarly, to also use the API in AI commands, select **"GPT4Free Local API"** as the default provider in the preferences.

When you send a query to the API, the G4F executable is **automatically started**. To save resources, it is also then terminated after a set duration (see [the Timeout option](#timeout)). This management process is automated by the extension in a reliable way, and there is no need for any user action.

### Options
#### Timeout
Raycast-g4f automatically ensures that the gpt4free local API has very little impact on power and memory usage. The **"G4F API Timeout"** configuration can be adjusted to change the duration for which the G4F API process is kept alive. For instance, if it is set to 600, then the G4F API will be terminated 600 seconds after it was started by the extension. This does NOT apply to G4F processes that you manually start.

## Getting started: Ollama

### Installation
1. Install Ollama from their website: https://ollama.com/download.
2. Follow the official instructions and download your preferred model.
3. Launch the "Manage Custom APIs" command in Raycast.
4. Look for the dropdown labelled "Ollama Model". If your Ollama installation is functional, a list of your installed models should automatically show up. Select the model you want to use.

### Usage
Similar to the G4F local API, just select "Ollama Local API" as your provider. You're good to go!

## Getting started: Custom OpenAI-compatible API

### Setup
1. Launch "Manage Custom APIs".
2. Scroll to the section on "Configure a custom OpenAI-compatible API".
3. Enter the API URL, API Key (optional) and any JSON config (optional).
4. Select the "Custom OpenAI-compatible API" provider in the extension preferences, or in the AI Chat settings dropdown.





## Notes
1. The "Manage Custom APIs" command was known as "Configure Local APIs" before v3.7.
