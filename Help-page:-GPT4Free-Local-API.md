Raycast-g4f supports integration with the gpt4free project: https://github.com/xtekky/gpt4free. You can host your own gpt4free API locally, and connect it to the extension. This opens up many possibilities, allowing for a great variety of up-to-date providers.

**Raycast-g4f automatically ensures that this API has very little impact on power and memory usage (read more below).**

## Getting started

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
3. Run the "Configure GPT4Free Local API" command in Raycast.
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

## Options
### Timeout
The **"G4F API Timeout"** configuration can be adjusted to change the duration for which the G4F API process is kept alive. For instance, if it is set to 600, then the G4F API will be terminated 600 seconds after it was started by the extension. This does NOT apply to G4F processes that you manually start.
