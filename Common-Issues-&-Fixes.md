1. **I get the following error: `INFO: Parser.lua:100:Unknown action`**

Be sure your downloaded TourGuide addon text files are saved in the `LF` format. This is commonly not the case if you are doing a `git pull` of the AddOn (perhaps an auto symlink setup) and configured your git settings to convert the text files to `CRLF` (generally a Windows thing).