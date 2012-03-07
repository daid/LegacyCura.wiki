![SkeinPyPy main window](https://github.com/daid/SkeinPyPy/raw/gh-pages/Screenshot-SkeinPyPy-3.png)
# About - What is SkeinPyPy?
SkeinPyPy is a project which aims to be an single software solution for 3D printing. While designed to be used with the Ultimaker 3D printer, it can be used with other RapRap based designs.

# Status - How is SkeinPyPy progressing.
### Current release
* Faster slicing with PyPy - (Done in Alpha1)
* Easy to use UI based on wxWidgets - (Done in Beta2)
* 3D model preview with OpenGL - (Done in Beta2)
* Parallel slicing - (Done in Beta2)
* Transparent 3D view - (Done in Beta2)
* GCode path preview - (Done in Beta2)
* [[Joris]] addon - (Done in Beta2)

### Next release
* Improved GCode path preview with topdown view - (Ready for Beta3)
* [[DepthComplexity_view]] - (Ready for Beta3)
* Pure Python firmware update - (Ready for Beta3)
* Rotate/Flip 3D model for printing - (Ready for Beta3)
* First run configuration wizard - (Work in progress for Beta3)

### Future
* Printing from within SkeinPyPy - (Planned for future)

# History
The name SkeinPyPy comes from the software package [Skeinforge](http://skeinforge.com/) in combination with [PyPy](http://pypy.org/). Skeinforge is a "slicer" which turns a 3D model into machine instructions. However, Skeinforge is quite slow and can take well over a hour to slice complex models.

Skeinforge is made in Python, and there is a project called [PyPy](http://pypy.org/) which is a faster Python implementation. Combining the two made "SkeinforgePyPy" which I later renamed to "SkeinPyPy".

Originally SkeinPyPy was just a package combining Skeinforge with PyPy and a few patches to make it easier to use. The package was made so it was ready to run and didn't require you to install anything else. It was also packaged with [PrintRun](http://reprap.org/wiki/Printrun) which handles the machine communication. These where the **Alpha** versions.

But it still was Skeinforge. The Skeinforge user-interface, with 260 configuration options, is a bit difficult to use. Many of the options don't apply to 3D printing. And configuration changes where not easy. Also, sharing configuration was not made easy.

So, the **NewUI** project was started. With input from many people, a new, easy to use, user-interface was created. Still using Skeinforge as backend, but without showing any of the Skeinforge horrible user-interface screens. And SkeinPyPy started to evolve from a "make Skeinforge faster" to "make a all in one, easy to use, 3D printing software package". These packages are the **Beta** versions.