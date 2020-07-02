A command-line utility to automatically translate _.xlf_ translation files using Google Translate

## Installation

This is a command-line utility.  To install this utility, run:

```bash
npm install -g xlf2xlf
```

This will install the utility globally so that it can be run from any location. The executable installed by this module is `xlf2xlf`.

## Options

### Mandatory
- `i` (alias: `in`) - The input .xlf file to translate;
- `o` (alias: `out`) - The name of the translated output file;
- `f` (alias: `from`) - The language code of the input file;
- `t` (alias: `to`) - The language code to translate to;

### Optional
- `c` (alias: `comment`) - Indicates if an XML comment should be prepended to the output file. **Default: true**;
- `r` (alias: `rate`) - Sets the rate limit for requests. **Default: 0** (the value should base on https://github.com/SGrondin/bottleneck#readme suggestions);
- `s` (alias: `skip`) - Skips translating and adds only target tag with boilerplate text. **Default: false**;