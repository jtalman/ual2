Unified Accelerator Libraries (UAL) software goes back ca 25 years, and is multifaceted. It has a tangled chronology, as well. "**Theoretical**" capability versus "**code** capability" is an important issue.

This document,

          https://github.com/jtalman/ual2/blob/main/docs/TheManual/CornellUSPAS.pdf

overviews the code capability. It is called the "Manual", here. It was created for the USPAS (U.S. Particle Accelerator School) course held in 2005 at Cornell University, in Ithaca, N.Y. 
It is probably the best single source for the actual code capabilities of this software. Limited
Electric Field tracking, "ETEAPOT", has been added since.

This directory,

          https://github.com/jtalman/ual2/tree/main/docs/TheBook/

overviews the theoretical capability. It is called the "Book", here. It is probably the best single source.
It is quite extensive!

Many documents intermediate between the Manual and the Book exist. Code examples, as well. These are mostly command line based, here called "Legacy". Code examples that are graphical user interface based, and generate sophisticated graphs have been ported. The originals are partially documented in the Manual.

"GUI-LATEST" **code** capability, mostly lost as of 2005, is now substantially present as of 2026.
This is a primary current focus.

"ual2" is the successor to "ual1", both short hand for a UAL repository.

UAL currently targets Alma Linux 9.

AlmaLinux 8 is probably ok. AlmaLinux 10 is probably ok. Any current linux flavor is likely to be readily tractable.

Such details are usually pretty minor. UAL has "full fledged" details, however!

The environmental variables set in "Dedicated Shell", tcshrc, are a signficant detail.

Another important detail / issue is the "Dedicated User", ualusr2011.

Instructions to add this user are in file

          $UAL2/OS-and-SHELL/add-dedicated-user

where UAL2 is an environmental variable in shell tcshrc,

          $UAL2 is /home/ualusr2011/git-gui-2/ual2/

Note that "Dedicated Directory",

          /home/ualusr2011/git-gui-2/

is implied, as well.

The .../ual2/ suffix is populated with the command,

          git clone https://github.com/jtalman/ual2

executed in the dedicated directory.

Another important issue is the C/C++ compiler gcc/g++.

The ca latest, gcc version 11.5.0, as of ca 2025, is mostly ok. A legacy root (CERN) build requires gcc version 4.8.5 or so. This code is provided in this git clone download.

These details, and others, are covered in more depth elsewhere. Hopefully, they can be mostly transparent to the user (ualusr2011), till he/she gets adequate traction.

The Cornell USPAS Manual mentions unnecessary specificaton. This is still the case. The steep learning curve makes this the best approach.

________________________________________________________________________

Again, UAL's "Legacy" component is primarily command line based. This must be built first. It can be "bootstrapped" into existence:

          https://github.com/jtalman/ual2/tree/main/bootstrap-instructions/minimal

Following this syntax exactly is recommended.

The command line examples can now be run, with care.

Continuing to the graphical example of the next stanza is recommended. Again, the environmental variables set in shell tcshrc are a signficant detail.

________________________________________________________________________

UAL's "GUI-LATEST" component requires the previous step, a fully built legacy component. Again, it is gui based. It is intended to be (fairly) easily configurable. A suggested run mode follows.

"GUI-LATEST":

          cd /home/ualusr2011/git-gui-2/ual2
          source OS-and-SHELL/TCSHRC-ual2
          pushd player
          make clean
          make
          popd
          ./run-script

NOTES:

    The sxf file and apdf file are set via the source command! 
              This, in turn, sets the initial timestamp.
              This initial timestamp can be edited.
                        Don't leave a blank space after "apdf"!

    Making the "temporary ~/.tcshrc file", /home/ualusr2011/git-gui-2/ual2/OS-and-SHELL/TCSHRC-ual2, permanent, might makes sense.
    This sets the terminal directory to /home/ualusr2011/git-gui-2/ual2/
    One can then rerun ./run-script as a quick spot check.
    Be mindful of overwriting an existing ~/.tcshrc file!

________________________________________________________________________

ENJOY!!
________________________________________________________________________
________________________________________________________________________
________________________________________________________________________


UAL has a newish, "developmental / exploratory", component.

This is oriented towards Solar System physics, most prominently the Sun's magnetic field.

Away from the solid and gaseous regions, spatial low pressure makes coherent "accelerator processes" feasible.

Probly not at the level of granularity assumed for the legacy and latest codebases!

It's not clear where this newest codebase is headed. Possibly just an archive where tentative code can be recovered for different, possibly new, project(s).

For now, this newish code is all in directory:
     https://github.com/jtalman/ual2/tree/main/utilities/


John Talman wishes to gratefully acknowledge:

     Song Ho Ahn (안성호)!
          https://www.songho.ca/index.html
     Thanks for some wonderful code!

     Paul Rademacher:
          https://github.com/libglui/glui
     Thanks for some wonderful code!

     Mike Bailey:
          https://web.engr.oregonstate.edu/~mjb/WebMjb/mjb.html
     Thanks for some wonderful code!
     Thanks for some brilliant instruction!
          glut, with glui, is a nice combo!!


YMMV!!   ;-)
________________________________________________________________________
