# Welcome to our Research Group!

This page contains a list of tools to get you up and running. The repository contains demo files and other useful goodies. This list may sounds long, but completing these steps right away will save you a lot of time down the line. To begin working with our group, please start by going through this list, install, and become familiar with these tools.

## Python

To get started with your research, your most important task is to get up and running with python. Please go through [Python](https://github.com/alexieleauthaud/RedWoodTools/wiki/Python) and [NoteBooks](https://github.com/alexieleauthaud/RedWoodTools/wiki/NoteBooks).

## Slack Chat

We have a Slack channel for regular communication. Send me an email and remind me to add you to our Slack channel. Slack is great for quick day-to-day messages, but is not a good way to keep track of plots and progress on your project. In order to keep track of your project, we will use GitHub and the wiki associated with github (like this one!).

## GitHub

Make a [GitHub account](https://github.com/join).

Request the [Student Developers Pack](https://education.github.com) which is free and will give you an unlimited number of private repositories.

Send me your github account name and I will add you to our team's private repository (it will be called RedWoods2017 and we will make a new repository each year). The team repository is independent from your repository for your project.

Start a new repository for each new project that you are working on. Start a wiki page for your project. **I expect you to document your progress using this wiki space** (check out how other team members use their [wiki space](https://github.com/egentry/dwarf_photo-z/wiki)). Go to _settings_ and _collaborators_ and add me as a collaborator on your project.

Add a link to your project repository to the wiki page of our groups private repository (e.g RedWoods2017)

Become familiar with how to use git. There are plenty of tutorials online. Here is a [git tutorial](https://github.com/ucsc-astro/coffee/blob/master/16_10_20_git/discussion.md) for example.

Note: there is a 1Gb limit on repositories. Therefore, don't add huge files to your repository! You should make sure that all your code for your project is on github. But don't add data files (unless they are small).

## Latex

We will write papers on latex, become familiar with latex! There are plenty of tutorials online. This repository contains some common latex templates.

We will probably usually submit papers to Monthly Notices.

I'd recommend getting [TexPad](https://www.texpad.com) for editing tex on your computer, I find that it makes paper writing faster.

A convenient set of latex templates (for writing reports, proposals) can be found on [the overleaf website.](https://www.overleaf.com/gallery/tagged/research-proposal#.WVaJChiZOZo)

## Citation manager

You need a system to manage references. I would recommend using Zotero. More details can be given [on this webpage](http://research.library.gsu.edu/zotero).

 [BibDesk](BibDesk). I maintain one giant file (all_refs.bib) that contains all my references and I just add new references with time. On ADS simply look at the bottom for "bibtex entry for this abstract". You will end up on a page like [this one.](http://adsabs.harvard.edu/cgi-bin/nph-bib_query?bibcode=2012ApJ...744..159L&data_type=BIBTEX&db_key=AST&nocookieset=1). Copy paste the "@ARTICLE ..." text into BibDesk. Use command K to generate an automatic citation key. Save the file!

You can also use Bibdesk to keep track of the PDFs of papers that you want to pull up often. Don't save PDFs for all your references, just the papers that you want to have handy. I save my PDFs under dropbox so that I can access them from both my desktop and from my laptop. This will come in handy: [ADSBIBDESK](https://pypi.python.org/pypi/adsbibdesk/3.2.0). Learn how to use it!

## Dropbox

Get a (free up to 5 Gb) dropbox account. You can use it to easily share files.

## The Science

Get a [Vox Charta](http://ucsc.voxcharta.org) account and join the UCSC portal.

To get started, familiarize yourself with these [papers](https://github.com/alexieleauthaud/RedWoodTools/wiki/The-Science).

I expect you to read the archive and to become familiar with the literature in your field. If you see a paper of interest to the group, please post in our slack channel.

Some other references and materials to become familiar with: [other reading materials ](https://github.com/alexieleauthaud/RedWoodTools/wiki/Other-Reading-Materials)

You can also search for paper on [ADS](http://adsabs.harvard.edu/ads_abstracts.html).
To search for a paper by Alice Alien type ^Alien,A in the search box.

## Overleaf

Sometimes we will use an online paper editor to work on paper together. We will use the [Overleaf](https://www.overleaf.com) online system.

Sign up for an overleaf account.

## Writing Paper

Writing your first paper isn' easy, I wrote up a lot of details on how to get started on [WritingPapers](https://github.com/alexieleauthaud/RedWoodTools/wiki/writingpapers).

## Evernote

It is important that you find a way to keep notes on what you are doing, where your files are located, and so on and so forth. While you may not have many files right now, you will quickly discover that it may become difficult to find code that you wrote only a year ago! I'd recommend getting [Evernote](https://evernote.com). I use it to keep notes on **everything**.

## Sync between computers

If you have both a laptop and a desktop, I'd recommend using _rsync_ in order to sync the two computers together.

## Directory Structure

Come up with a smart and sustainable directory structure right from the beginning. The directory structure that you put in place now will probably be what you use for the rest of your career! And you will reach a point where you have enough directories that finding files can become an issue. So start right away with something that is sustainable. An example might be


* Work: putting all you work under one directory makes it easier to Rsync just this directory

   Project 1

     - Code : this is your git repository

     - Figures : you might choice to put the figures in the repository 

   Project 2

   Presentations

   Papers

   SideProjects: small tasks that you do for random people
      
     - Bob

     - Alice 

   Proposals

* Private
* Data : keep all your data stored in a separate directory. You may fill up your hard disk in which case it will then be easy to move the /Data directory into a separate hard drive for example. You may also want to exclude certain parts of the /Data directory from backup.

## DS9

Install [DS9](http://ds9.si.edu/site/Home.html) to view astronomy images ("fits" files).

## TopCat

[TopCat](http://www.star.bris.ac.uk/~mbt/topcat/) is a very useful interactive tool to visualize and explore data. Install TopCat and try to read in some data files. It can read both ascii or fits. Fits files are a common data format in Astronomy.

## This Repository and Wiki

Please help keep this repo and wiki up to date! 
Add useful files, documents, or demos so that we can all benefit!
If you find a great resource, or a new trick, please share with the group, and add a page to this wiki. Don't ask me before adding something, just go ahead and do so! Just note that this is a public repository. Our team wiki is a private repository.

## Other Ressources

http://www.astrobetter.com/wiki/Wiki+Home