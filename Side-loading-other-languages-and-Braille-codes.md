If you have created or downloaded an alternative translation/transcription for the Canute 360 (See [[Translating Canute into other languages and Braille codes]]) then you can side-load it on to your Canute by following these instructions:

Using an automated translation into Russian (using DeepL Pro and Liblouis):
 - (The original files can be found here if you wish to study them: [ru_RU.UTF-8%40ru-litbrl-detailed](https://github.com/Bristol-Braille/canute-ui/tree/deepl-ru/ui/locale/ru_RU.UTF-8%40ru-litbrl-detailed/LC_MESSAGES))
 - Download the `ru-locale.zip` ZIP file (below) and extract it to an SD card. The SD card can be your current one or a blank one, but extracting the ZIP will overwrite your current `canute_state.txt` file, therefore change your current language and Braille code.
 - As a result you should have the following in the root of your SD card: `canute_state.txt` (file) and `~/locale/` (directory). The latter contains a series of nested directories and three files, of which the `MO` file contains the final translations.
 - Once you put this into your Canute it will restart and be in Russian. 

N.B. This only translates and transcribes the *menus* and the *help*. It doesn't change the books themselves, nor the encoding used (US-BRL-ASCII or EuroBraille, nor the book titles (which will be represented in US Computer Braille).

Please note that currently we do not support non-ascii file names for BRF files. Please get in contact if this presents an issue for you and we will prioritise it as a future development.

[ru-locale.zip](https://github.com/user-attachments/files/27204210/ru-locale.zip)
