# Device Module "Babelfish"

## Module Information
This package is still experimental and will be integrated into a future version of piTelex.
Experience reports to the author (see below) are welcome!

### Dependencies

* piTelex release 2025-02 or later

* | Python<br>Module | Install | Anaconda |
  | --- | --- | --- |
  | openai | pip3 install openai --break-system-packages| conda install openai

### Command Line Arguments

* None.

### Config File Parameter


* |Parameter| Default | Type/Range | Description|
  |---------|---------|------------|------------|
  |openai_api_key|none|string|Your personal api key at openai.com|
  |language|none|string|target language|

## Description

Wikipedia writes: _“The Babel Fish is a fictional creature from the novel The Hitchhiker's Guide to the Galaxy by Douglas Adams, which has since become a well-known symbol for machine-based translation systems. The babel fish is described in the novel as a small creature that can be inserted into the ear and enables the wearer to understand all spoken languages. Adams explains this concept by describing the babelfish as a symbiote that feeds on external brainwaves and secretes their meaning directly into the wearer's brain in the form of telepathic energy. Douglas Adams based the name Babel fish on the biblical story of the Tower of Babel and the subsequent Babylonian confusion of languages from the Book of Genesis.”_

piTelex will be able to do this too. 
You will need an OpenAI API key and the corresponding version of piTelex.

* The key can be obtained from https://platform.openai.com/ for small money.
* Download the [Babelfish extension](https://github.com/rwobrecht/babelfish/blob/main/Babelfish.zip) (zip file) and unpack it into the piTelex standard directory.
>[!NOTE]
>This will overwrite `telex.py` and `txDevArchive.py`, consider to make backup copies of the original files first :-)
* Install the openai python module as the user that runs piTelex: `pip3 install openai --break-system-packages`
>[!NOTE]
>Depending on your OS version, it might be necessary to install pip first: `sudo apt install python3-pip`
* Activate and configure the Babelfish module in piTelex' configuration file (`telex.json`), see below for an example.
* (Re-)Start piTelex.

If you now receive a telex, e.g. in English or Swahili, it will be printed out as usual.
After receiving the telex, the machine starts up again and prints out the translation...

### Configuration file snippet
```JSON
      "babelfish": {
        "type": "babelfish",
        "enable": false,         # false means 'Not active', true means 'work for me!'
        "openai_api_key": "sk-proj-naturally_your_not_mine._but_it_is_not_expensive",
        "language": "deutsch"    #YOUR Language. Babelfish will translate all incoming telex to this 
       }
```
>[!NOTE]
>Contributed by Wolfram Henkel.
>Your enthusiastic thanks to telex 38718 are welcome.
