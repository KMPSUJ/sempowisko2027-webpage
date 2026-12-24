<!--
Add here global page variables to use throughout your website.
-->
+++
author = "KMPSUJ"
title = "SeMPowisko 2027"
mintoclevel = 2

# uncomment and adjust the following line if the expected base URL of your website is something like [www.thebase.com/yourproject/]
# please do read the docs on deployment to avoid common issues: https://franklinjl.org/workflow/deploy/#deploying_your_website
# prepath = "yourproject"

# Add here files or directories that should be ignored by Franklin, otherwise
# these files might be copied and, if markdown, processed by Franklin which
# you might not want. Indicate directories by ending the name with a `/`.
# Base files such as LICENSE.md and README.md are ignored by default.
ignore = ["node_modules/"]

# RSS (the website_{title, descr, url} must be defined to get RSS)
generate_rss = true
website_title = "SeMPowisko 2027"
website_descr = "Webpage for the XXV International Math-Science conference SeMPowisko 2026"
website_url   = "https://sempowisko.com/page/2027"
+++

<!--
Add here global latex commands to use throughout your pages.
-->

<!-- Dual-language macro -->
\newcommand{\duallang}[2]{
@@multilang
@@lang-en
#1
@@
@@lang-native
#2
@@
@@
}

<!-- Change icon based on light/dark mode macro -->
\newcommand{\dualcolor}[2]{
@@multicolor
@@icon-dark
#1
@@

@@icon-light
#2
@@

@@
}

<!-- Handy faq macro -->
\newcommand{\faq}[2]{~~~
<strong>
#1
</strong>~~~ #2}

<!-- print kmpsuj mail -->
\newcommand{\mailsempo}{[kmpsuj@uj.edu.pl](mailto:kmpsuj@uj.edu.pl)}

<!-- LaTeX-style sempowisko sign -->
\newcommand{\SeMPowisko}{$\large \hbox{S} \normalsize \kern{-.25em}\raisebox{-0.2ex}{\hbox{e}}\raisebox{-.2ex}{\hbox{\large M\normalsize}}\kern-.1em \raisebox{.1ex}{\hbox{\large P\normalsize}}\kern-.3em \raisebox{.2ex}{\hbox{o}} \kern{-.2em} \raisebox{.4ex}{\hbox{w}}\raisebox{-.1ex}{\hbox{i}}\hbox{s}\raisebox{.2ex}{\hbox{k}}\kern-.25em \raisebox{-.2ex}{\hbox{o}}$}

<!-- przekreśl mi ten tekst tak żeby była taka pozioma linia wzdłuż niego -->
\newcommand{\strike}[1]{~~~<span style="text-decoration:line-through">#1</span>~~~}

<!-- handy timetable macro -->
\newcommand{\harmitem}[6]{~~~<li>~~~ __!#1__ #3 ~~~<span class="harm-opt">~~~#4~~~</span>~~~ \duallang{_(location: #2)_}{_(lokalizacja: #2)_} ~~~</li>~~~}

<!--
nice, centered figure with caption and ability to scale it: 
example: \figcentered{/assets/galeria/nowy_zarzad.jpg}{Zaprzysiężenie nowego zarządu KMPS UJ}{100%}
-->
\newcommand{\figcentered}[3]{
@@fig-centered
~~~
<img src="!#1" alt="!#2" style="width: !#3;" />

<p>#2</p>

<p style="font-size: var(--normal);">
</p>
~~~
@@
}
