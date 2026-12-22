# How does this shit work

## vim

The vimrc contains a pretty standard vim configuration with not too much fluff
plugins include:
- ultisnips for latex snippets
- vimtex for latex support in vim
- Some QOL + Appearance stuff
there is some other stuff in there, if you're confused, just ask AI

In the vim folder you will also find a tex.snippets file,
this is where all the latex snippets are located, obviously for the
whole setup to work this file needs to be in the correct spot, i might 
make a thingy that automatically sets this up, but for the moment you'll just
have to do it yourself :)

## zathura

there is a zathurarc file that just changes the color of zathura to fit that 
of the vim setup, this also has some QOL, as with tex.snippets this gotta be in 
the correct place for the setup to work
I
Most of the heavy lifting for how zathura works with the setup happens in the vimrc

## newlatex

This is a bashscript that you can configrure such that when you run:
    newlatex projext_name
it will generate a project folder with a preamble file, a build folder and the
tex file that will be the actual latex code

## preamble.tex

This is just my personal latex preable with some stuff in there for theorem boxes
and language shenanigs and other random stuff i use, feel free to create your own
(this file is located in my main latex projects folder, where it gets grabbed by 
newlatex to put into the project folder, this also means that for each project
you can have a different preamble (i never do this))

## workflow

go to your main latex folder with your projects
    cd latex (for me)
make a new project
    newlatex project
    cd project
open vim
    vim project.tex
use the "init" snippet (just type init TAB into the vimfile and the skeleton will be
generated) to start the file and press :w to save the empty latex file then 
press \ll to start zathura. Then just enjoy typing your shortcuts into the vim
to compile your latex code into zathura just press :w in normal mode 


