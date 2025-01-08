## Coding project

The aim of the coding project is to:
- familiarize yourself with git and GitHub workflows
- familiarize yourself with code documentation
- translate equations into code
- connect the different lensing quantities (convergence, deflection angles, lensing potential) and test their correspondances
- Understand object-oriented programing with classes, definitions, and inheritance
- understand unit testing
- meaningfully contribute to an established strong lensing software package
- improve documentation and usability of a software package

Upon completion of this project, you become a contributor to lenstronomy and will be added as a contributor for the next release version and publication.

### 1. Set up your contribution environment

You will be contributing to the [lenstronomy](https://github.com/lenstronomy/lenstronomy) software.
- Follow the [contribution guidelines](https://github.com/lenstronomy/lenstronomy/blob/main/CONTRIBUTING.rst) and make a new branch on your Github repository.
If you are less familiar with GitHub, please read through the [Basic Github usage wiki page](https://github.com/sibirrer/strong_lensing_lectures/wiki/Computing/Basic-Github-usage.md).

I recommend you using an IDE (integrated development environment) or a dedicated code editor. Among the popular (with free student versions) are
- [VS Code](https://code.visualstudio.com)
- [PyCharm](https://www.jetbrains.com/pycharm/)

Both these editors have automatic GitHub integrations. I recommend using them.

- Read about PEP8: https://peps.python.org/pep-0008/ . This is the official recommendation for writing Python code, which is very helpful when code is shared between collaborators.


### 2. Familiarize yourself with the lenstronomy lens model conventions and the unit tests that should guarantee reliability
- The [BaseClass](https://github.com/lenstronomy/lenstronomy/blob/main/lenstronomy/LensModel/Profiles/base_profile.py) will be inherited and any individual profile must follow these same conventions.
- The [Elliptical Power-law mass distribution (EPL)](https://github.com/lenstronomy/lenstronomy/blob/main/lenstronomy/LensModel/Profiles/epl.py) gives you an example of an implementation and documentation.
- The code needs to be tested. Look at the [corresponding unit tests for the EPL model](https://github.com/lenstronomy/lenstronomy/blob/main/test/test_LensModel/test_Profiles/test_epl.py). The key is that these tests confirm something we know or we want to impose 
(i.e. against a simpler case, or a special case where the solution is analytically known).
- All lens models are tested such that the numerical derivatives correspond to the (often analytical) quantities. Take a look at the [numerical derivative tests](https://github.com/lenstronomy/lenstronomy/blob/main/test/test_LensModel/test_numeric_lens_differentials.py).


### 3. Familiarize yourself with the numerical profile integrals
lenstronomy has routines to numerically integrate lensing convergence to compute deflection angles and lensing potentials. 
Familiarize yourself with the [integration routines](https://github.com/lenstronomy/lenstronomy/blob/main/lenstronomy/LensModel/convergence_integrals.py) and the associated
[tests of the numerical profile integrals](https://github.com/lenstronomy/lenstronomy/blob/main/test/test_LensModel/test_convergence_integrals.py).


### 4. Improve documentation of two lens profiles
Pick two lensing profiles from the [list of lens models](https://github.com/lenstronomy/lenstronomy/tree/main/lenstronomy/LensModel/Profiles) (discuss it with the Professor to make sure it is feasible), go through the code and make sure you understand the code. Improve the documentation if necessary and make a pull request.
The documentation should contain:
- Proper references to journal articles introducing these models
- Proper documentation strings for all definitions
- LateX formulae to be displayed in the html documentation.

Make edits on separate git branches for each lens model and make one pull request per lens model from the separate branch. Only one feature per pull request. The assignment is complete once you address all the review requests and the pull request is merged.


### 5. illustrate numerical integration and compare with existing solutions
- Open a jupyter notebook
- Chose a lens model of your choice from the list available in lenstronomy
- Compute the convergence on a grid
- Perform the numerical integration to calculate the deflection angles and lensing potential
- Compare the results with the exact solution from lenstronomy. What could have caused the differences?
- Submit the jupyter notebook with good documentation and markdowns

_Hint_: Inspire yourself by the [test routines of the convergence integrals](https://github.com/lenstronomy/lenstronomy/blob/main/test/test_LensModel/test_convergence_integrals.py). 


### 6. (bonus, or even final project suggestion) Implement a new lens profile
Implement a new mass model in lenstronomy from the literature that has not been implemented yet. Make sure you follow the same guidelines and document and test the code.