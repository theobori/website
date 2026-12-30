---
title: Improving my nix-converter Emacs integration
date: "2026-12-29"
---

## Introduction

I've started learning Emacs, more specifically, [GNU Emacs](https://www.gnu.org/software/emacs/) a while ago. During this time, I had written a first version of the command-line tool [nix-converter](https://github.com/theobori/nix-converter). It allows you to convert a configuration language to [Nix](https://nix.dev/manual/nix/2.35/language/) language and vice-versa, for example, JSON to Nix and Nix to JSON. I thought it would be interesting to use it directly within my favorite text editor, Emacs.

So I wrote an Emacs package initially named nix-converter.el, later I renamed it emacs-nix-converter. I was pretty satisfied with it, it mets my needs, I could directly convert Emacs regions, save the conversion result to a buffer and so on. It was working very well and was simple to use.

Later I got the opportunity to write other Emacs packages for fun, such as qbittorrent-transient. Then I discovered some Elisp libraries designed specifically to integrate CLI into Emacs and provide a complete and intuitive user interface

Recently, I came across my emacs-nix-converter package again and I reread its source code with a more experienced eye. I wanted to rewrite it from scratch to improve it.

## Objective

My goal is simple, I want to write a Transient interface for nix-converter. I'll draw inspiration from what I've seen in other projects and from what I've done for qbittorrent-transient. I want to preserve all the features of emacs-nix-converterp if possible.

## The nix-converter tool

Before continuing to read this blog post, it is important to highlight some specific features of nix-converter.

### Read

The tool can either read from the standard input of the associated process or read from a file by specifying its path using the `--filename` or `-f` option.

### Write

The tool can only write to the standard output of the associated process.

### Help message

As a reminder, here is the CLI help message.

```text
Usage of nix-converter:
  -f string
        Read input from a file (shorthand)
  -filename string
        Read input from a file
  -from-nix
        Convert Nix to a data format, instead of data format to Nix
  -l string
        Configuration language name (shorthand) (default "json")
  -language string
        Configuration language name (default "json")
  -sort-iterators string
        If possible, it sorts iterators, specify them separated by ',' like 'list,hashmap'
  -unsafe-keys
        If possible, it skips double quotes around hashmaps keys
```

## Implementation

So I implemented the [Transient interface for nix-converter](https://github.com/theobori/nix-converter-transient), faithfully following its command-line options.

### Data source

If the `--filename` or `-f` option is not present on the command line, then the active Emacs region is used as the source, and its contents are passed to nix-converter. If neither is possible, an error is reported to the user.

### Data destination

The resulting conversion output can replace the contents of an active Emacs region, be written to a buffer, or be written to a file.

### Flexibility

The Transient menu allows you to use any source with any destination.

### Async

The nix-converter process is handled asynchronously, so the Emacs user is not blocked by the program's execution. Although the program runs quickly, I find this approach cleaner.

### Overview

Below is a screenshot of the menu.

<center>
<img src="/nix-converter-transient.png" class="img-center">
</center>


## Conclusion

I'm pleased with the result, the Emacs integration of nix-converter is now more comprehensive and natural than before. I think I'll probably integrate some of my other CLIs into Emacs in the same way. Recently, I found the time to integrate [lueur](https://github.com/theobori/lueur), which is also a text conversion tool.
