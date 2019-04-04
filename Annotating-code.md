# git

I nice approach I followed while annotating code is to use git for this.
On the start of the project dump the code into git and create a separate branch
to perform annotations. (this branch does not need to be kept compiling but might.

Next when you want to look at the annocations / remarks you can use one of the following tools:

https://github.com/wspringer/difr


Pretty print it

enscript -1rG --line-numbers -p out.ps --highlight=python \
  -c inputfile.py