# Final project



Below you can find a list of potential projects to take on.
Pick one of the projects or come up with your own one. If you have your own idea, please discuss with the Professor before starting.

## Possible projects

### Neural network lens finding

- Generate LSST-like images of strong lenses with SLSim
- use a CNN or vision transformer classifier neural network and train lenses and non-lenses
- apply your trained neural network to the LSST static strong lensing search challenge (available soon) 
or else on a separate test set.
- Which lenses can you find? Which ones are overlooked? Would you do better with visual inspection?


### Calculating the population of lensed exotic transients

Transients can, for example, be
- Kilonovae
- Black hole - Black hole mergers
- Fast Radio Bursts (FRBs)
- Gamma Ray Bursts (GRBs)
- Pop III stars

Implement population in SLSim and run the forecast.


### Calculate the number of exotic lens configurations
- How many double source plane lenses are there?
- How many Einstein zig-zac lenses are expected in the entire universe?
- Can you think of another exotic configuration? How likely are these phenomena?

You can use and extend SLSim to make these forecasts.


### Pseudo double source plane lenses
Given the number of expected lenses to be of order 100'000, how near-identical are pairs of lenses to look like, 
such that they can be used as a defacto double source plane lenses?
- Perforom a forecast of lenses with SLSim
- Assess how close nearest-pairs of lenses are look-alike and how much scatter they introduce in their estimated mass.
- Perform a forecast how pseudo double source plane lenses can constrain cosmology pretending them to be double source plane lenses with
increased measurement uncertainties. You can use [hierArc](https://github.com/sibirrer/hierArc/blob/main/notebooks/double_source_plane.ipynb) to run the forecast.


### Model your favorite lens
Pick a strong lensing system that has data from either HST or JWST and model the lens with lenstronomy. Try to reproduce the literature analysis. 
Do you come to the same conclusion?


### Strong lensing of merging pairs of galaxies
Describe the lensing phenomenology when you have two massive galaxies merging (or being close in projection).
What image configurations can we expect? How often do we expect certain image configurations?
Make a predictions on the abundance and configurations of such lensing configurations.


## Deliverables

A report in the form of a publication with the [AAS template](https://journals.aas.org/aastex-package-for-manuscript-preparation/).
You can also find the template from [overleaf](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.overleaf.com/latex/templates/aastex-template-for-submissions-to-aas-journals-apj-aj-apjs-apjl-psj-rnaas/vwyggrqvhcgz&ved=2ahUKEwj7q-rz5oKMAxWJKlkFHXTSCa0QFnoECB4QAQ&usg=AOvVaw3tEClMzAvme1zYNVCA_nKJ).
The report in the form of a paper should contain an introduction with a motivation, a main body of text describing the analysis, and a discussion and conclusion.
The report should be complemented by any analysis notebook that is required to reproduce the work.


## Timeline
- March 17th: Outline of project with literature search and suggestions sent to Prof.
- by-weekly check-ins on progress on Wednesday lectures
- final submission May 07