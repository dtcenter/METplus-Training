##################################
METplus |metplus_version| Tutorial
##################################

The METplus Tutorial provides hands-on guidance for using the METplus
verification framework after it has been successfully installed. The
tutorial is designed to help users of all experience levels work with
METplus, from running basic use cases to exploring advanced verification
techniques. Whether evaluating model forecasts or analyzing ensemble
output, the tutorial provides step-by-step instructions and practical
examples to support workflows.

The tutorial focuses on practical applications of METplus, including
grid-to-grid and grid-to-point comparisons, ensemble verification, and the
use of custom configurations to tailor workflows to user's specific needs.

The METplus v|metplus_version| practical consists of 11 sessions. The first six sessions
contain instructions for running individual MET tools directly on the command
line, followed by instructions for running the same tools as part of a METplus
use case. The remaining sessions dive into special applications of METplus and
the Analysis tools available in the METplus suite.

Tutorial Format and Tips
========================

**Tutorial Format**

Throughout this tutorial, code blocks with a white background should be
copied from your browser (or with the copy button in the upper right corner
of the block) and pasted on the command line, e.g.:

.. code-block:: text

  echo "Let's Get Started"

.. important::

  Text in **GREEN boxes** contains important information that you need to
  be aware of. Please read carefully.

.. note::

  Text in **BLUE boxes** contains useful notes, such as hints, tips, or
  helpful links.

.. admonition:: Sample Output

  Text in **PURPLE boxes** titled Sample Output is output from a command
  or log file.

.. admonition:: File Contents

  Text in **PURPLE boxes** titled File Contents is the contents of a file,
  such as configuration settings to review or edit. These boxes also have a
  copy button for pasting settings into a file.

**Tutorial Tips**

.. important::

  **Please read the instructions carefully!**
  In some cases there are two sets of instructions where only one
  set of copyable instructions should be executed (i.e. bash vs. csh).
  Ignoring the information and simply copy/pasting the command line
  instructions may result in unintended consequences.

.. note::

  Instructions in this tutorial use **vi** to open and edit files.
  If you prefer to use a different file editor, feel free to substitute
  it whenever you see **vi**.

.. _tutorial_tips_nowrap:

.. note::

  Many of the ASCII output files in this tutorial contain very long lines,
  which are much easier to read with line wrapping turned off. In **vi**,
  type ``:set nowrap`` after opening a file. To make this the default
  behavior, run the following command once:

  .. code-block:: text

    echo "set nowrap" >> ~/.exrc

.. note::

  Instructions in this tutorial use **display** and **gv** to view image
  and PostScript files, **convert** to convert PostScript files to other
  image formats, and **ncview** to view NetCDF files. If you prefer to use
  a different tool, feel free to substitute it.

.. note::

  These tools are available on the supported machines (NCAR Casper,
  NOAA Ursa, and NCAR RAL machines). If you are running the tutorial on
  your own system, you will need to install them yourself.

You may navigate through this tutorial by using the menu navigation on the left sidebar.

.. important::

  If you discover any typos, error in the run commands, incorrect output listed,
  or any other issues while completing the tutorial, you are encouraged to submit
  your findings to the METplus team in a
  `GitHub Discussions <https://github.com/dtcenter/METplus/discussions>`_.
  Be sure to provide what session and specific page you encountered the issue on.

Please follow the link to the appropriate session:

.. toctree::
   :maxdepth: 5
   :numbered:

   Basic_Verification_Statistics_Review
   Preliminary_work_METplus_setup
   Session_1_Grid-to-Grid
   Session_2_Grid-to-Obs
   Session_3_Analysis_Tools
   Session_4_Ensemble_and_PQPF
   Session_5_MODE_and_MTD
   Session_6_Track_and_Intensity
   Session_7_Feature_Relative_Use_Cases
   Session_8_METplus_Analysis_Tools
   Session_9_Python_Embedding
   Session_10_Subseasonal_to_Seasonal_S2S
   Tutorial_Survey
