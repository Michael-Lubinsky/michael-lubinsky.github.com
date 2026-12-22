## Tools and Programs

<https://onboard-cli.vercel.app/> code visualizer for big codebase



## OCR image to text or markdown 
Extract plain text from any image
<https://github.com/kouhxp/textsnap>. 
<https://github.com/byrizki/rusto-rs>

<https://into.md/>

<https://github.com/amitxm/AIDocPrep>

 
<https://github.com/datalab-to/marker>

https://www.datalab.to/blog/marker-2   pip install marker-pdf

<https://github.com/baidu/Unlimited-OCR>

<https://github.com/PADDLEPADDLE/PADDLEOCR>

https://sygal.app/
###
<https://github.com/mikefarah/yq>  easily read, filter, update, merge, and convert structured data such as YAML, JSON, XML, CSV, and TOML

<https://apps.apple.com/us/app/windows-app/id1295203466?mt=12> Remote Desktop from Mac To Windows

<https://github.com/crescentpartha/CheatSheets-for-Developers>

<https://lobste.rs/s/2jdvxa/what_are_some_your_favourite_developer>

<https://github.com/pranshuparmar/witr> Why this proces is running

MongoDB TUI <https://github.com/kopecmaciej/vi-mongo>  
Visidata <https://www.visidata.org/>

## Markdown tools

<https://panwriter.com/> Markdown editor  
<https://github.com/omibranch/qnote> Markdown tool viewer  
<https://github.com/microsoft/markitdown> Convert everything to markdown
<https://github.com/Michaelliv/markit> Convert everything to markdown



### JSON tools
command-line json viewer <https://jless.io/> 

```
jq '[path(..)|map(if type=="number" then "[]" else tostring end)|join(".")|split(".[]")|join("[]")]|unique|map("."+.)|.[]'

For example:

    $ curl -s 'https://ip-ranges.amazonaws.com/ip-ranges.json' | jq -r '[path(..)|map(if type=="number" then "[]" else tostring end)|join(".")|split(".[]")|join("[]")]|unique|map("."+.)|.[]'
```
https://news.ycombinator.com/item?id=44637716  jq  
https://github.com/noperator/jqfmt  

## CSV in terminal

<https://github.com/gurgeous/tennis>  CLI for printing stylish CSV tables in your terminal.
```
auto-detect CSV vs TSV (or semis, or pipes)
also works great with JSON/JSONL or SQLite
titles, row numbers, zebra stripes, border styles
sorting, filtering, head/tail
--peek to get a quick summary
```
  

### CSV toolkits
https://github.com/medialab/xan   XAN is a command line tool to process CSV files  
https://github.com/medialab/xan/blob/master/docs/cookbook/dataviz.md

https://bioinf.shenwei.me/csvtk/  
https://qsv.dathere.com/  
https://miller.readthedocs.io/  CSV, JSON processing

### GUI for CSV files
https://superintendent.app/  
https://www.tadviewer.com/


### Parquet 
<https://medium.com/@2nick2patel2/parquet-is-the-new-csv-for-python-0c0630afb57c>

<https://github.com/raulcd/datanomy>

<https://vitruves.github.io/carquet/>

<https://github.com/datasetq/datasetq>

brew install kaushiksrini/parqeye/parqeye

<https://github.com/kaushiksrini/parqeye>

<https://news.ycombinator.com/item?id=45959780>

### DB Modelling Tools ERD

<https://github.com/ManyakRus/image_database>

<https://habr.com/ru/articles/1011576/> 

<https://medium.com/@kanishks772/from-code-to-diagram-in-seconds-the-lazy-developers-guide-b48987837bd3>  
<https://datasherpa.blog/>  
<https://medium.com/@billcoulam/i-tested-17-data-modeling-tools-one-was-the-clear-winner-ce2b7fc7c20e>

<https://monodraw.helftone.com/> diagram tool

### PDF Tools
<https://pdfmergely.com/> PDF merge
Djvu to PDF convertor
<https://vak.dreamwidth.org/1607376.html#comments>
<https://habr.com/ru/articles/1104458/>

https://github.com/SteveTheKiller/KillerPDF PDF EDITOR
### PDF parser
<https://github.com/opendataloader-project/opendataloader-pdf>

### PDF to text 
brew install poppler  
pdftotext -layout your_file.pdf output.txt

### PDF to Markdown

<https://news.ycombinator.com/item?id=49923638>

### MELD for diff
<https://meldmerge.org/>

### Folders navigation / file manager

<https://github.com/jarun/nnn>

<https://github.com/gokcehan/lf>

https://github.com/sxyazi/yazi. <https://yazi-rs.github.io/>

<https://crates.io/crates/lstr>

<https://github.com/solidiquis/erdtree>

<https://github.com/Canop/broot>

<https://github.com/juftin/browsr>

<https://github.com/houqp/kiorg>

### Others
<https://www.linuxlinks.com/100-awesome-must-have-tui-linux-apps/>

<https://github.com/navig-me/telert> sends notifications when your terminal commands or Python code completes

гайд по настройке рабочего окружения: Linux, VScode, Python  
<https://habr.com/ru/companies/timeweb/articles/916040/>

### Others

<https://tools.simonwillison.net/>

<https://toolbrew.co/>

<https://cobalt.tools>

https://www.thateasy.me/ 

<https://devtoys.app/>
```
30 tools by default, and many more to be downloaded
#### Converters
 Cron Parser
 Date
 JSON Array to Table, CSV
 JSON <> YAML
 Number Base
#### Text
 Escape / Unescape
 List Comparer
 Markdown Preview
 Analyzer & Utilities
 Text Comparer
#### Encoders / Decoders
 Base64 Image
 Base64 Text
 Certificate
 GZIP
 HTML
 JWT
 QR Code
 URL
#### Formatters
 JSON
 SQL
 XML
#### Generators
 Hash / Checksum
 Lorem Ipsum
 Password
 UUID
#### Graphic
 Color Blind Simulator
 Image Converter
#### Testers
 JSONPath
 Regular Expression
 XML / XSD
#### Third party
 Duplicate Detector
 File Splitter
 JSON Schema
 JSON to PHP
 JSON to C#
 PNG Compressor
 Randomizer
 RESX Translator
 RSA Generator
 Semver Calculator
 Text Delimiter
 ULID Generator
 XSD Generator
 ```
