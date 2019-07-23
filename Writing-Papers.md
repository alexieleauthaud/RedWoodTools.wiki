# Writing Papers

Writing papers is not easy. These steps will help you get started and to learn the basic rules to follow.

## First steps

Read the papers below in order to learn how to write a good paper. Don’t read these papers for their science content. Instead, read them to understand 1) what their structure is, 2) the kind of phrases that are used, 3) how to write captions, 4) writing style used in astronomy, 5) notation style (e.g. photo$z$’s, stellar mass $M_{\odot}$, halo mass $M_{\rm 200 b}$).

This is an observational paper: [Bundy et al. 2010](https://github.com/alexieleauthaud/RedWoodTools/blob/master/PaperExamples/Bundy2010.pdf)

Read this paper three times.
First, just read the paper (doesn’t matter if you don’t understand the science). Read with an eye to how the papers “flows”. How are arguments presented?
Second, read and look at the structure and all of the text I added in blue
Third, look at the text highlighted in magenta. These are examples of useful phrase constructions that you can use in your papers.

Now here are some other papers to read: 

https://arxiv.org/pdf/1809.07326.pdf

https://arxiv.org/pdf/1609.04402.pdf

https://arxiv.org/pdf/1211.6804.pdf

https://arxiv.org/pdf/1504.05578.pdf

http://adsabs.harvard.edu/abs/2012MNRAS.426.2719R

Read and pay attention to how the structures are different. Also read text in highlight to get ideas about how to structure phrases and arguments.

When you get stuck writing you own paper (e.g., how to write a caption). Come back and look at what these papers did and copy what they did. Don’t plagiarize (don’t copy the text!). But do copy the structure, the style, and stuff like that. For example, you can copy the layout of the results section, etc, etc. You can look and see how a discussion section was structured. Use these papers to look and see what common notation is, how to write captions, etc ….

In the arxive, it can be useful to know that you can download the latex source for a paper. This can be really useful if you want to know for example, how someone got their equations or notation to look a certain way. Also good if you want to know how they got tables to look a certain way.

## Writing

Start writing your paper as soon as you start with analysis. Here is how to get started :

1. Download the MNRAS template for papers. It is also available on this repo.
2. Pick a citation manager (bibdesk, zotero, mendeley, …)
3. Either write your paper in overleaf (online), or using TexPad (on your computer)
4. Pick a title
5. Put in the sections. The standard format is: abstract, introduction, data, methods, results, discussion, summary and conclusion. Modify this as you see necessary. For example, sometime you may need a ‘theoretical framework’. Not all papers have a discussion section.
6. Start to fill in the sections with simple sentences and a simple description of what you plan to write about. By doing this, you can start to flesh out the subsections. You are looking to put subsections in the correct logical flow. For example, in one subsection you might write.

_This is how we measure galaxy-galaxy lensing. Lensing equations go here. The radial bins that we use go from r=0.1 to R=10 Mpc. We use 10 bins. Describe how we apply calibration factors. We use jack-knife to get errors. Describe here what kind of errors are captured via jack-knife. Our signal is measured in physical units._

7. In your draft, write the key central questions in your introduction (just a few sentences is fine). Write a short paragraph that starts with “the goal of this paper is” (see second to last paragraph in the Bundy et al example). Just use simple words for now, doesn’t have to yet be publication ready.
Add the standard sections to the introduction (cosmology etc).

8. Next think about the main FIGURES that your paper will have. In the draft, put down where the figures go. For example, you can write.

_A figure showing the lensing signals goes here._

9. Start your analysis and start making your results figures. When you have a figure in your results section, put it in the draft. Add captions to the figures right away.

10. One you have all of your methods and results figures, and are happy with them, you can start to write the methods and results section.

11. After that, try and write the introduction. To write a good introduction, you will need to read the literature and learn the big picture. Take a week or two (or more) doing this all in one go. Read, read, read …… You need to have all of the information in your head. Cite the relevant previous papers. You don’t have to cite everything. Not all previous work is useful/relevant/important. Formulate the central question. Make sure that your introduction “flows”. Start with the big picture and central question. Then what do we know about this topic. What are the outstanding issues. What is the goal of your paper, how do you build on previous work, and how will you answer, or provide insight, to the central question.

12. Now that you have the big picture in your head, think about discussion topics. Write the discussion section if there is one.

13. Write summary and conclusions.

14. Write abstract.

15. Revise,  revise, revise. Refine, and perfect. **YOU** are responsible for making sure everything in the paper is perfect (text, grammar spelling, flow …..)


## Important rules

Before sending me a draft:
* Always spell check 
* Make sure figure have proper labels and captions
* Make figures look nice. In the early phases of a draft, you will have simple sentences in the draft, that is totally fine. But I do want you to make the figures start to look publication quality right at the beginning when you put them in.
* Reference figures from the proper places in the draft (even if there is no other text). You can simply write:  Figure \ref{myfig} displays this. Then your figures will be in the right order. It is hard to read a draft when the figures are out of order.

## Common notation

* \newcommand{\photoz}{photo-$z$~}
* \newcommand{\photozs}{photo-$z$s~}
* \newcommand{\zphot}{\ensuremath{z_\mathrm{phot}}}
* \newcommand{\dsrand}{\ensuremath{\Delta\Sigma_\mathrm{rand}}}
* \newcommand{\dsx}{\ensuremath{\Delta\Sigma_\times}}
* \newcommand{\h}{\ensuremath{h^{-1}}~}

Always spell out explicitly what you halo mass is (virial? critical? 200b?)

Cite properly. Here is a paragraph with examples.

_Since its first detection two decades ago by \citet{Brainerd:1996}, g-g lensing has matured from a low signal-to-noise ($S/N$) novelty into a sophisticated cosmological probe with recent measurements reaching out to scales beyond 50 \h Mpc with high signal-to-noise \citep[\eg][]{Mandelbaum:2013}. With new large lensing surveys such as the Dark Energy Survey \citep[DES,][]{Dark-Energy-Survey-Collaboration:2016}, the Kilo Degree Survey (KiDS, \citealt{Kuijken:2015}), and the Hyper Suprime Cam (HSC) survey\footnote{\url{http://hsc.mtk.nao.ac.jp/ssp/}} collecting high quality lensing data for thousands of square degrees, g-g lensing measurements will soon reach even greater precision. Space-based lensing missions such as \textit{Euclid} \citep{Laureijs:2011} and the Wide Field Infrared Survey Telescope \citep[WFIRST,][]{Spergel:2013} will launch within the next decade with even greater capabilities and in tandem, the Large Synoptic Survey Telescope \citep[LSST,][]{LSST-Science-Collaboration:2009} will collect 20,000 deg$^2$ of lensing quality data._

Notice how to use \citep, \citet, and \citealt.

## Examples of standard sections of the introduction

There are two standard sections in the introduction. One that presents the layout of the paper. And one that states basic assumptions. Here are some examples:

Present sections and at the same time a preview of results:

_This paper presents a high signal-to-noise ($S/N=30$) g-g lensing measurements for the BOSS ``constant mass" (CMASS) sample using 250 degrees$^2$ of lensing data (Sections  \ref{data} and \ref{ds_computation}). We show that the amplitude of the lensing signal is in tension with predictions from a variety of BOSS mock catalogs that reproduce the clustering of CMASS (Section \ref{results}). This may indicate that our data prefer a low value of the amplitude of matter fluctuations at low redshifts, a failure of standard models of the galaxy-halo connection, or may be a signature of the effect of baryons on the matter distribution. A discussion of our results, including detailed tests for systematic effects, is presented in Section {\ref{discussion} and summarized in Section \ref{conclusions}._

Just presents the sections:

_The layout of this paper is as follows. The data are described in_
_$\S$\ref{cosmos_survey} followed by the presentation of the g-g_
_lensing, clustering, and SMF measurements in_
_$\S$\ref{measurements}. The theoretical background_
_is described in in $\S$\ref{theory}. We strongly encourage the reader to refer to_
_Paper I for a complete description of the theoretical foundations for_
_this work. Our main results are presented in_
_$\S$\ref{results}. Finally, we discuss the results and draw up our_
_conclusions in $\S$\ref{discussion} and $\S$\ref{conclusions}._

Short version of basic assumptions:

_We assume a flat $\Lambda$CDM cosmology with $\Omega_{\rm m}=0.31$, $\Omega_\Lambda=0.69$, H$_0=00~h$^{-1}$~km~s$^{-1}$~Mpc$^{-1}$. Unless noted otherwise, distances are expressed in comoving coordinates._

Longer version of basic assumptions:

_We assume a WMAP5 $\Lambda$CDM cosmology with $\Omega_{\rm m}=0.258$,_
_$\Omega_\Lambda=0.742$, $\Omega_{\rm b}h^2=0.02273$, $n_{\rm_
  _s}=0.963$, $\sigma_{8}=0.796$, $H_0=72$ km~s$^{-1}$~Mpc$^{-1}$_
_\citep[][]{Hinshaw:2009}. All distances are expressed in physical Mpc_
_units. The letter $M_h$ denotes halo mass in general whereas \m is_
_explicitly defined as $M_{200b}\equiv M(<r_{200b})=200\bar{\rho}_
_\frac{4}{3}\pi r_{200b}^3$ where $r_{200b}$ is the radius at which the_
_mean interior density is equal to 200 times the mean matter density_
_($\bar{\rho}$). Stellar mass is noted $M_{*}$ and has been derived_
_using a Chabrier Initial Mass Function (IMF). Stellar mass scales as_
_/H_0^2$. Halo mass scales as /H_0$. All magnitudes are given on_
_the AB system._

(don’t copy these word for word because that would be plagiarism)

## Comments

Here is the notation that I will use when commenting on your papers:
* Underline: an item that needs to be fixed that is one of the standard things that you should know (things described in this page, proper citations, spell out acronyms, etc ....). 
* S: spelling
* AKW: awkward phrase. To be re-written more clearly.
* FLOW: flow of the paragraph/section needs to be improved.
* LOGIC: logical connection with previous paragraph or phrase needs to be clarified.
* C: improper use of citation style
* CITE: citation needed
* E: sentence isn't english, needs to be rewritten
* TL: sentences are too long. Needs to be shortened.
* A: acronym. Either spell it out if used for the first time. Or you have already spelled this out and you should be suing the acronym.

## Other stuff

url’s sometimes break things. You can try this.

\footnote{Also see \url{http://www.sdss3.org/dr9/tutorials/lss_galaxy.php}.}.

Proper quotations in latex look like this: the ``pivot halo mass’'

Filter sets: photometry from the ground-based COSMOS catalogs (filters $u^*, B_J, V_J, g^+, r^+, i^+, z^+, K_s$)